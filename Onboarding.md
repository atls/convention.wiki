## Github

Если ещё нет - то создаём аккаунт на [Github](https://github.com/signup)

> [!TIP]
> Чтобы постоянно не вводить логин/пароль мы рекомендуем использовать [Passkey](https://docs.github.com/en/authentication/authenticating-with-a-passkey/signing-in-with-a-passkey)

## 2FA
Для обеспечения безопасности всех используемых ресурсов команды мы используем [2FA](https://habr.com/ru/companies/1cloud/articles/277901/)
- Настраиваем 2FA через Яндекс Ключ
- [Android](https://www.google.com/url?sa=t&source=web&rct=j&opi=89978449&url=https://play.google.com/store/apps/details%3Fid%3Dru.yandex.key%26hl%3Dru&ved=2ahUKEwjugMex5bKMAxUXGxAIHY-VHx0QFnoECAoQAQ&usg=AOvVaw19-9fArNUXihz8LSbLoq6w)
- [iOS](https://www.google.com/url?sa=t&source=web&rct=j&opi=89978449&url=https://apps.apple.com/ru/app/%25D1%258F%25D0%25BD%25D0%25B4%25D0%25B5%25D0%25BA%25D1%2581-%25D0%25BA%25D0%25BB%25D1%258E%25D1%2587-%25D0%25B2%25D0%25B0%25D1%2588%25D0%25B8-%25D0%25BF%25D0%25B0%25D1%2580%25D0%25BE%25D0%25BB%25D0%25B8/id957324816&ved=2ahUKEwjmtOa75bKMAxVtIRAIHZZ6O-sQFnoECAoQAQ&usg=AOvVaw20IZfxBrpZly-XfOLn9IOk) ([альтернатива с синхронизацией по iCloud](https://raivo-otp.com))

> [!TIP]
> Почему Яндекс Ключ, а не, скажем, Google Authenticator? Да всё просто, Яндекс Ключ позволяет сохранять резервные копии, на случай замены устройства, защищая их вашим паролём, в то время, как Google просто снесёт все ваши данные, без возможности их переноса

## Keys

- Настраиваем [SSH](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent)
- Настраиваем [GPG](https://docs.github.com/en/authentication/managing-commit-signature-verification/generating-a-new-gpg-key)
> [!TIP]
> Из всех предлагаемых клиентов мы рекомендуем ставить https://gpgtools.org
- Делаем [тестовый коммит](https://docs.github.com/en/authentication/managing-commit-signature-verification/signing-commits), дабы убедиться что [подпись работает](https://docs.github.com/en/authentication/managing-commit-signature-verification/about-commit-signature-verification)

## Accounts
Консолидируем внешний облик аккаунтов 

> [!IMPORTANT]
> Никнеймы - должны быть идентичны для всех аккаунтов, допускаются (в силу требований разных платформ спец. символы, но, никнейм должен быть идентичен)

> [!TIP]
> Например: torinasakura, torin_asakura, torin-asakura

Это позволит нам не пинговать вас постоянно с вопросами: а какой у тебя никнейм ${platformName}, а просто добавить вас в командные пулы сэкономив нам всем время

> [!IMPORTANT]
> То же относится и к фотографиям. На всех аккаунтах должна быть одинаковая фотография

### GitHub
- Имя и Фамилия латиницей
- В разделе Bio указываем через меншенинг команду @atls
- В настройках профиля включаем [`Include private contributions on my profile`](https://docs.github.com/en/account-and-profile/setting-up-and-managing-your-github-profile/managing-contribution-settings-on-your-profile/showing-your-private-contributions-and-achievements-on-your-profile)

### Telegram
- Имя и Фамилия латиницей

### Figma
> [!TIP]
> Этот пункт необходим только клиентсайд разработчикам: фронтенд, мобилы и прочие НЕбэкенды/опсы

- Имя и Фамилия латиницей

## Mail Client
Настройте почтовый клиент для вашей операционной системы

Мы используем [Yandex 360](https://yandex.ru/support/yandex-360/customers/mail/ru/mail-clients) для организаций. В целом, тут всё как у Google Workspace, с той лишь разницей, что он замкнут в собственной экосистеме, что, впрочем, никому ещё не мешало.

> [!IMPORTANT] 
> Так как на данный момент все уведомления из Github'a приходят исключительно в формате писем, реакция на них должна быть максимально оперативной

### macOS
Мы рекомендуем использовать стандартный клиент Mail от Apple, с ним почти никогда не бывает проблем и он вполне достойно справляется почти с любыми нагрузками и количеством писем

## Linux
Мы рекомендуем использовать [Thunderbird](https://www.thunderbird.net/ru/). В целом, он такой же как Apple Mail с точки зрения стандартных фичей, однако, имеет свой маркетплейс плагинов. Впрочем, пока ещё не было прецедентов, чтобы требовалась установка каких-либо плагинов для ведения работы.

## News
Подписываемся на наш [внутренний канал](https://t.me/atls_lab), там мы периодически публикуем разные полезные штуки