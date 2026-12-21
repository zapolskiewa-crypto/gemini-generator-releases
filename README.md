# Gemini Image Generator

Последовательная генерация изображений в **Gemini** и **ChatGPT** для Windows x64.
Интерфейс на русском и английском. Видео доступно в Gemini.

[Скачать установщик 1.0.9](https://github.com/zapolskiewa-crypto/gemini-generator-releases/releases/latest)

Python устанавливать не нужно. Для генерации нужны Chrome, интернет и собственные аккаунты сервисов.

## Покупка и активация

- [Купить ключ / поддержка в Telegram](https://t.me/ZPL_Works)
- [Страница проекта на itch.io](https://anastasiia-shepovalova.itch.io/gemini-image-generator)

После покупки вставьте персональную ссылку itch.io целиком в поле активации приложения и нажмите «Активировать». Не передавайте её другим людям. Подписки и ограничения Google/OpenAI не входят в лицензию приложения.

## Обновления

Приложение автоматически проверяет новые версии на GitHub. Установка выполняется после согласия; кнопка «Позже» позволяет продолжить работу без обновления. Подпись и контрольная сумма проверяются автоматически, лицензия и пользовательские файлы сохраняются.

В версии **1.0.2** исправлены удаление чатов Gemini, переход между заданиями ChatGPT и загрузка референсов. Добавлены восстановление загрузки через выбор файла и сообщения о состоянии очереди. Работу генерации владелец подтвердил на домашнем ПК. Версия **1.0.3** сохраняет этот код генерации и дополнительно исправляет перезапуск после обновления; исправление проверено отдельно на собранном EXE.

Обновление с 1.0.1 предлагается после публикации подписанного манифеста. Если старая сборка выдаёт `Permission denied` при обновлении, закройте приложение и установите новую версию через Setup.exe вручную. Рабочая копия приложения должна быть закрыта перед установкой.

Этот репозиторий предназначен для распространения релизов. Ключи покупателей и закрытые ключи подписи здесь не публикуются.


## Version 1.0.9 — Gemini islands UI fix (December 21, 2026)

Updates selectors and page interaction logic for the December 21, 2026 Gemini Web UI rewrite (`boq-bard-web/islands`), restores reference attachment confirmation and the «Create image» tool toggle, adds authenticated Playwright context download fallback (`=d` full-resolution converted losslessly to PNG), and increases Windows clipboard retry resilience.

Исправлена работа после обновления интерфейса Gemini (`islands`, 21 декабря 2026): поле ввода, режим «Создание изображений», подтверждение референсов, определение ответа, кнопка «Стоп» и удаление чатов. Добавлено скачивание готовых изображений в полном разрешении (`=d` → PNG) через контекст браузера при блокировке canvas.


## Version 1.0.8 — Nano Banana 3 in-chat retry & error detection fix

Fixes consecutive in-chat `🔄` retries when Gemini recreates a chat (resets the per-chat retry counter in each new chat), recognizes additional Nano Banana 3 soft-error responses (`I encountered an error doing what you asked. Could you try again?`, `I seem to be encountering an error...`), removes the 5-second delay on error/refusal exits, and waits cleanly through post-Stop shimmer placeholders.

Исправлен повтор генерации в каждом новом чате (сброс счётчика повторов), добавлено распознавание новых фраз ошибок Nano Banana 3, убрана лишняя 5-секундная пауза при ошибке и улучшено ожидание мерцающего плейсхолдера картинки.


## Version 1.0.7 — Nano Banana 3 / December Gemini retry fix

Fixes false 180-second `_is_generating()` waits (`[aria-label*='Загрузка']`), detects Nano Banana 3 soft refusals (`I'm having a hard time fulfilling your request...`), and automatically clicks the dropdown «Повторить» (`refresh`) menu item directly in the same chat.

Исправлено 3-минутное ожидание после текстового отказа, добавлено распознавание отказов Nano Banana 3 и автоматический повтор через выпадающее меню кнопки «Повторить».


## Version 1.0.6 — updater progress bar & restart UI

Adds a download progress bar (`%` and MB), shows a topmost restart window while installing updates, launches the updated window normally instead of hidden, and cleans up temporary update archives. Also includes all `1.0.5` Gemini `Neon` fixes.

Добавлено окно прогресса скачивания обновления (`%` и МБ), видимое окно перезапуска при установке, корректный запуск новой версии поверх окон и очистка временных файлов (включая все исправления `1.0.5` для Gemini `Neon`).


## Version 1.0.5 — Neon "Create image" tool & instant refusal retry

Automatically enables the `Create image` (`Создание изображений`) tool in new Gemini `Neon` image chats, stops false 3-minute `chat-loading-animation` waits on finished text responses, and retries text-AI refusals immediately.

Добавлен автовыбор режима «Создание изображений» в новых чатах Gemini (`Neon`), убрано ложное 3-минутное ожидание из-за `chat-loading-animation` и ускорен повтор при отказе «работающий с текстом».


## Version 1.0.4 — Gemini Neon / lr26 UI fix

Fixes premature generation cutoffs, reference upload hydration/clipboard locking, and conversation deletion (`gem-menu-item[data-test-id="delete-button"]`) under the updated November 2026 Gemini Web UI (`lr26` / `Gemini Neon`).

Исправлены преждевременный обрыв ожидания генерации, подтверждение вставки референсов и удаление чатов в новом интерфейсе Gemini (`Gemini Neon` / `lr26`).


## Version 1.0.3 — update restart fix

Fixes automatic restart after updating. Generation code is unchanged from the home-tested 1.0.2. When upgrading from 1.0.2 or older, the OLD updater may still display `Security validation failure: parent process has different executable!`. Close the message, open the application from its shortcut and verify version 1.0.3. Alternatively, close the app and install the new Setup over it. The fix applies to subsequent updates initiated by 1.0.3. Updates remain optional.

При обновлении со старой версии её обновлятор ещё может показать эту ошибку после замены файла. Закройте сообщение, откройте приложение ярлыком и проверьте версию 1.0.3. Альтернатива — установка нового Setup поверх старой версии. Исправление действует для последующих обновлений из 1.0.3.
