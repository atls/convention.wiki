## Работа с `Issues`

Issues — это место где мы обсуждаем всю важную работу, от начала (создание issue) и до конца (закрытие issue).

Важно чтобы обсуждение по той или иной задаче/проблеме проходило внутри Issue. Это позволяет отследить историю в случае возникновения такой проблемы, а также даёт возможность просто делиться ссылкой на Issue или конкретный комментарий внутри Issue.

[Об Issues на GitHub Docs](https://docs.github.com/en/issues/tracking-your-work-with-issues/about-issues)

### `Issue Labels`

Сам по себе Issue не несёт никакого «смыслового окраса». Для этого, мы применяем лейблы.

Например:

- Issue с лейблом *documents* — это задача или проблема, которая относится к документации
- Issue с лейблом *feature* — означает что там лежит какая-то информация о фиче
- Issue с лейблом *bug*, ну ты понял

Поэтому ***очень желательно***, чтобы Issues не оставались без лейблов. Список доступных лейблов доступен с правой стороны Issue, заголовок Labels:

![add label](https://github.com/atls/convention/assets/3940885/79fe415f-f1bd-432c-bb2e-6134f3d71402)

[Управление Лейблами на GitHub Docs](https://docs.github.com/en/issues/using-labels-and-milestones-to-track-work/managing-labels)

### Правила работы с `Issues`

#### Обязательно:

1. Каждая `Issue` должна быть оформлена по шаблону - баг, фича, chore, documentation и т.д. Обычно в наших репозиториях идут шаблоны. Если нет, можно взять
    1. [`Templates`](https://github.com/atls-lab/template/tree/master/.github/ISSUE_TEMPLATE)
    2. [`Tools`](https://github.com/atls/tools/tree/master/.github/ISSUE_TEMPLATE)
2. `Issue` обязательно должна быть привязана к `Milestone`. Если нужного нет - создать, проставить сроки. [Наши правила работы с ними](https://github.com/atls/convention/wiki/Milestones)
3. Если в проекте есть `Project` - связать и указать статус.

#### Опционально:
1. Если работа по `Issue` начата, но не завершена, а рабочий день закончился или вам надо переключиться на другую задачу - необходимо комментарием описать текущий прогресс и дальнейшие планы. [Пример](https://github.com/delta-doc/web/issues/325#issuecomment-1944131496)