# Frontend тестовое задание

## Контекст

- Есть QuestionCard.
- Контент вопроса приходит как JSON (TipTap), формулы через KaTeX.
- Пользователь кликает быстро, API иногда косячит.

---

# Часть 1. Архитектура компонента

## 1) Структура `QuestionCard`

```text
QuestionCard
├── QuestionHeader (meta: номер, тема, прогресс, demo badge)
├── QuestionStem (TipTapRenderer + KaTeX)
│   ├── TipTapContent
│   └── InlineMath / BlockMath (KaTeX)
├── AnswerOptions (список вариантов)
│   ├── AnswerOption (radio/card item)
│   └── SelectionFeedback (выделение/иконки)
├── ActionBar
│   ├── CheckButton
│   ├── NextButton (optional)
│   └── StatusPill (loading/error)
└── ExplanationPanel (conditional)
    ├── ExplanationContent (TipTapRenderer + KaTeX) OR Placeholder
    └── DemoPaywall (if demo)
```

## 2) Где хранится состояние

### Локально в `QuestionCard`

- **`selectedAnswerId`**: локально.
  Причина: transient UI input, относится только к текущему вопросу.
- **`isChecked`**: локально.
  Состояние «ответ зафиксирован/проверен пользователем».
- **`checkStatus`**: локально (`idle | checking | success | error`).
  Для disabled/спиннеров/ошибок и устойчивости.
- **`checkResult`**: локально (например `{ correct: boolean, correctAnswerId?: string }`).
  Для подсветки правильности и логики показа explanation.
- **`renderErrors`**: локально (ошибки KaTeX/TipTap рендера, чтобы показать fallback и не уронить карточку).

### Глобально (store / cache / query layer)

- **`questionById` / `questionContent`**: глобально (или кэш запросов).
- **`userMode` / `isDemo` / entitlement**: глобально.
- **`attemptHistory` / progress / аналитика**: глобально.
- **`request dedup / mutation state`** (если используется): в слое данных, вне UI.

## 3) Что сбрасывается при смене `questionId`

При изменении `questionId`:

- **Сбрасывается**:
  - `selectedAnswerId = null`
  - `isChecked = false`
  - `checkStatus = idle`
  - `checkResult = null`
  - `renderErrors = []`
- **Не сбрасывается**:
  - `isDemo/userMode`
  - глобальный прогресс/статистика
  - кэш вопросов

## 4) Что будет, если пользователь кликает очень быстро

Основные риски:

- Двойной `checkAnswer` → 2 запроса → гонка ответов → UI может показать результат «не к тому вопросу».
- Пользователь меняет выбор, пока идёт `checking`.
- Ответ API приходит с ошибкой/таймаутом.

Механики устойчивости:

- **Lock на время `checking`**:
  - запрещаем повторный `Check` и (в строгом режиме) изменение выбора.
- **Request token / attemptId**:
  - на `onCheckAnswer` генерируем `attemptId`
  - при обработке ответа проверяем актуальность: `attemptId` тот же и `questionId` тот же
  - иначе игнорируем «поздний» ответ
- **Idempotency (опционально)**:
  - передавать `attemptId` на сервер, чтобы сервер не создавал дубли
- **Ошибки API**:
  - состояние `checkStatus=error`, показываем retry, explanation не показываем

---

# Часть 2. Псевдокод логики

## 1) Модель состояния

```text
State:
  questionId
  selectedAnswerId: string | null
  isChecked: boolean
  checkStatus: idle | checking | success | error
  checkResult: { correct: boolean, correctAnswerId?: string } | null
  attemptToken: string | null
  isDemo: boolean
  hasExplanation: boolean
```

## 2) Derived flags (disabled/UX)

```text
canSelectAnswer = (checkStatus != checking) AND (isChecked == false)  // строгий вариант
canCheck        = (selectedAnswerId != null) AND (checkStatus == idle) AND (isChecked == false)
canRetry        = (checkStatus == error)
canShowExplanation = (isChecked == true) AND (checkStatus == success) AND hasExplanation
```

## 3) Смена вопроса

```text
onQuestionChange(newQuestionId):
  questionId = newQuestionId

  selectedAnswerId = null
  isChecked = false
  checkStatus = idle
  checkResult = null
  attemptToken = null

  clearRenderErrors()
```

## 4) Выбор ответа

```text
onSelectAnswer(answerId):
  if !canSelectAnswer:
    return

  selectedAnswerId = answerId
```

## 5) Check answer (устойчиво к быстрым кликам и гонкам)

```text
onCheckAnswer():
  if !canCheck:
    return

  isChecked = true
  checkStatus = checking

  token = generateUniqueToken()
  attemptToken = token

  request = api.checkAnswer({
    questionId: questionId,
    answerId: selectedAnswerId,
    attemptId: token
  })

  request.then(response):
    if attemptToken != token:
      return  // ignore stale

    checkResult = {
      correct: response.correct,
      correctAnswerId: response.correctAnswerId
    }
    checkStatus = success

  request.catch(err):
    if attemptToken != token:
      return

    checkStatus = error
    // explanation нельзя показывать: check неуспешен
```

## 6) Retry после ошибки

```text
onRetryCheck():
  if !canRetry:
    return

  isChecked = false
  checkStatus = idle
  checkResult = null

  // пользователь жмёт Check снова
```

## 7) Показ explanation (строго после check)

```text
renderExplanation():
  if !isChecked:
    hide()

  if checkStatus != success:
    hide()

  if !hasExplanation:
    showEmptyState("Explanation отсутствует")

  if isDemo:
    showPaywallOverlay(
      text="Объяснение доступно в полной версии",
      cta="Оформить подписку"
    )
  else:
    showExplanationContent()
```

## 8) Если пользователь меняет ответ после check

Два допустимых UX-режима (выбрать один):

1) **Строгий**: после `isChecked=true` выбор заблокирован до следующего вопроса/reset.

2) **Гибкий**: смена ответа делает предыдущую проверку невалидной и сбрасывает check:

```text
onSelectAnswer(answerId):
  if checkStatus == checking:
    return

  selectedAnswerId = answerId

  if isChecked == true:
    isChecked = false
    checkStatus = idle
    checkResult = null
    attemptToken = null
```

---

# Часть 3. Edge cases и UX

## 1) Explanation отсутствует

- После успешного `check`:
  - либо блок explanation **не показывается**,
  - либо показывается empty-state: `“Объяснение недоступно для этого вопроса”`.
- Важно: отсутствие explanation не должно ломать layout (без резких прыжков).

## 2) В stem только формулы

- `QuestionStem` рендерит только KaTeX.
- Должны быть адекватные отступы/переносы.
- Если формула слишком широкая:
  - либо горизонтальный скролл внутри stem,
  - либо адаптивный перенос (в рамках возможностей KaTeX), но без поломки всей карточки.

## 3) В stem очень длинный текст

- Stem должен нормально скроллиться (обычно вместе со страницей).
- `ActionBar` должен оставаться доступным:
  - sticky снизу или
  - кнопки доступны после вариантов.
- На загрузке — skeleton/placeholder, чтобы избежать layout shift.

## 4) KaTeX упал с ошибкой

- Карточка не падает целиком.
- В месте формулы — fallback: `“Не удалось отобразить формулу”`.
- Опционально — показать исходный LaTeX (read-only), чтобы пользователь не потерял смысл.

## 5) Пользователь меняет ответ после check

- **Строгий режим**:
  - опции заблокированы,
  - подсказка: `“Ответ уже проверен. Перейдите к следующему вопросу.”`
- **Гибкий режим**:
  - при смене ответа скрываем explanation,
  - убираем подсветку правильности,
  - возвращаем `Check` в активное состояние,
  - подсказка: `“Вы изменили ответ — нажмите ‘Проверить’ снова.”`

## 6) Пользователь в demo режиме

- После `check` показываем `ExplanationPanel`, но:
  - контент explanation **заблюрен** (или частично скрыт),
  - сверху overlay:
    - текст: `“Объяснение доступно в полной версии”`
    - под-текст: `“Оформите подписку, чтобы видеть разбор решений и подсказки.”`
    - CTA: `“Оформить подписку”`
    - secondary: `“Подробнее”` / `“Продолжить без объяснений”`

---

## Примечания по устойчивости UI

- Дедуп запросов `checkAnswer` и игнорирование stale-ответов обязательны.
- До успешного `check` explanation не показывается никогда.
- При смене `questionId` всегда полный reset локального state.
