# Test Driven Development (TDD)

Подход к написанию кода, который заключается в написании теста, который заранее проваливается, и только после этого к написанию кода чтобы удовлетворить тест. Далее, тест усложняется или добавляется новый тестируемый функционал, который опять делает тест провальным. После чего пишется код для удовлетворения этого теста. И так далее.

![image](https://github.com/atls/convention/assets/44067768/3e23fd7c-e93c-4bb8-a38d-820ac0f80e22)

# Что тестируется

Для фронтенда тестируются две области:
- проверка верстки
- проверка функционала, бизнес логики

# Какие бывают тесты

- **Unit**: тест некой единицы кодовой базы. Напр., функцию, хук, UI компонент.
- **Integration**: тест нескольких единиц кодовой базы и их взаимная работа. Напр., фрагменты.
- **e2e (End to end)**: тест процесса или сценария использования приложения. Напр., страница регистрации тестируется так:
  - попадание на страницу
  - ввод логина/пароля
  - получение сообщения о валидности/невалидности введенных данных
  - в случае валидности - проверяется следующий этап. Это может быть попадание на страницу подтверждения регистрации, страница приложения или что-либо другое

# Как запускать тесты

[Особенно обратить внимание что можно указывать название файла который хотим тестировать, а так же на `--watch`](https://github.com/atls/tools#тестирование)

# Подготовка к написанию тестов

## Необходимые пакеты

### Глобально:

- `@atls/config-jest` - наш конфиг `jest`. Устанавливаем в корень проекта

### Локально в каждом пакете:

- `jest` - одна из стандартных библиотек написания тестов
- `react testing library` - библиотека для тестирования приложений на `React`
- `emotion/jest` - библиотека для тестирования UI написанного с помощью `emotion` (CSS-in-JS)

## Необходимые настройки

Если используем `Next.JS`, то надо добавить в `next.config.js`:

```js
module.exports = {
  compiler: {
    reactRemoveProperties: true
  }
}
```

Благодаря этому в дев и билд не попадут аттрибуты `data-testid`, которые нам могут понадобится для тестов сложных компонентов/фрагментов.

# Как пишем тесты

Возьмем в качестве примера такой компонент:

```tsx
import React               from 'react'
import { FC }              from 'react'
import { memo }            from 'react'
import { useMemo }         from 'react'

import { Box }             from '@ui/layout'

import { ProgressElement } from './progress.element'
import { ProgressProps }   from './progress.interfaces'

export const Progress: FC<ProgressProps> = memo(({ percent, color = 'pink' }) => {
  const currentPercent = useMemo(() => {
    if (percent < 0) return 0
    if (percent > 100) return 100

    return percent
  }, [percent])

  return (
    <Box
      position='relative'
      width='100%'
      height={3}
      borderRadius='f2'
      backgroundColor='gray'
      flexShrink={0}
    >
      <ProgressElement
        position='absolute'
        top={0}
        left={0}
        height={3}
        width={`${currentPercent}%`}
        backgroundColor={color}
        borderRadius='f2'
      />
    </Box>
  )
})
```

Этот обычный прогрессбар:

![image](https://github.com/atls/convention/assets/44067768/080b226e-72dd-4084-badc-2ad8fe4f7afb)

Что мы можем у него протестировать?

1. Верстка - проверить что сам компонент рендерится, его дети рендерятся, а так же имеют необходимые стили
2. Функционал - при передаче значения `percent` в пропсах - отображает нужный нам прогресс

Тест для него будет выглядеть следующим образом:

```tsx
// Здесь мы обозначаем среду для `jest`, в которой будет выполняться тест.
// Для фронтенда это всегда будет `jsdom`
/**
 * @jest-environment jsdom
 */

import { RenderResult }  from '@testing-library/react'
// Расширение для правил тестирования, чтобы можно было задействовать `toHaveStyleRule`
import { matchers }      from '@emotion/jest' 
import { render }        from '@testing-library/react'

import React             from 'react'

// Берем провайдер темы и объект темы с локального пакета - для правильной работы `styled-components`
// необходимо обязательно рендерить тему
import { ThemeProvider } from '@ui/theme'
import { theme }         from '@ui/theme'

// Сам тестируемый компонент
import { Progress }      from './progress.component'

// Расширяем мэтчеры тестирования с помощью `@emotion/jest`
expect.extend(matchers)

type CustomRender = (element: React.ReactNode | React.ReactNode[]) => RenderResult

// Создаем кастомный рендер - чтобы не повторятся в наших тестах с рендером темы
const customRender: CustomRender = (element) => render(<ThemeProvider>{element}</ThemeProvider>)

// С `describe` начинается группа тестирования. С его помощью обозначаются группы тестов, 
// которые можно логически объединить в одну область тестирования. Можно обходиться и без этого,
// но тогда тесты будут разрозненны и тяжело читаемы в результате тестов.
describe('Progress component', () => {

  // Это уже наш тест. Описываем что тестируем и передаем фукнцию с тестом.
  // К `it` можно добавлять "модификаторы". Напр.:
  // - `it.only` - из всех тестов в файле будет выполнятся только этот
  // - `it.skip` - этот тест будет пропускаться
  it('renders correct percent width', () => {
    const testPercent = 50
    
    // Рендерим наш компонент.
    const { container } = customRender(<Progress percent={testPercent} />)

    // Т.к. наш компонент не имеет каких либо кнопок, инпутов или текста, то 
    // поиск его в дереве происходит стандартным `querySelector`.
    const progressBar = container.querySelector('div > div > div')

    // Проверка что такой элемент в дереве нашелся
    expect(progressBar).toBeTruthy()

    // Проверка что у элемента есть правило ширины и оно соответствует значению выше.
    expect(progressBar).toHaveStyleRule('width', `${testPercent}%`)
  })

  it('applies the correct color', () => {
    const testColor = 'pink'
    const { container } = customRender(<Progress percent={50} color={testColor} />)

    const progressBar = container.querySelector('div > div > div')

    // Проверяем что наш компонент при заданных пропсах имеет в стилях значение из темы.
    expect(progressBar).toHaveStyleRule('background-color', theme.colors[testColor])
  })
})
```

Рассмотрим другой пример уже с действием, т.е. с кликом.

Тут мы тестируем тултип. Он рендерится при клике по элементу, к которому прикреплен:

![image](https://github.com/atls/convention/assets/44067768/1d2ebbf5-8b6d-4cf1-9175-f6c9e40fc853)

Наша цель теста:
- проверить верстку, стили
- проверить функционал - рендер по триггеру (клик, ховер)

```tsx
/**
 * @jest-environment jsdom
 */

import { RenderResult }  from '@testing-library/react'
import { fireEvent }     from '@testing-library/react'
import { act }           from '@testing-library/react'
import { render }        from '@testing-library/react'

import React             from 'react'

import { ThemeProvider } from '@ui/theme'

import { Tooltip }       from './tooltip.component'

type CustomRender = (element: React.ReactNode | React.ReactNode[]) => RenderResult

// 
global.ResizeObserver = jest.fn().mockImplementation(() => ({
  observe: jest.fn(),
  unobserve: jest.fn(),
  disconnect: jest.fn(),
}))

const customRender: CustomRender = (element) => render(<ThemeProvider>{element}</ThemeProvider>)

describe('Tooltip component', () => {
  it('renders with text', async () => {
    const { findByText, getByText } = customRender(
      <Tooltip trigger='hover' container={<span>Tooltip text</span>}>
        <span>Click me</span>
      </Tooltip>
    )

    const triggerSpan = getByText('Click me')

    expect(triggerSpan).toBeTruthy()

    act(() => fireEvent.click(triggerSpan))

    const tooltipText = await findByText('Tooltip text')

    expect(tooltipText).toBeTruthy()
  })
})
```

# Правила `data-testid`

Компонент `Switch` - `data-testid='switch-{...}'`

Если необходимо добавить уникальный `testid` через пропсы, то добавляем в конец как ID.

Нейминг = '{название компонента/фрагмента где используем}-{уточняющее название компонента/фрагмента}-{ID или еще уточнение}'