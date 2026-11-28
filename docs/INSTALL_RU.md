# Установка OZK Donations в OBS Studio 33 (Windows x64)

1. Скачайте **OZK-Donations-0.6.6-OBS33-Windows-x64** из [последней успешной сборки](https://github.com/DIMI0007/ozk-donations/actions/workflows/build-only-windows.yml) и распакуйте архив.
2. Полностью закройте OBS. Если обновляете плагин, сохраните копию прежней папки `ozk-donations`.
3. Скопируйте **саму папку** `ozk-donations` из архива:
   - Обычная OBS или OBS из Steam: в `C:\ProgramData\obs-studio\plugins\` (откройте через Win+R).
   - Portable OBS: в `plugins\` внутри папки OBS, рядом с `bin` и `data`. Это же место используется при запуске с `--portable`.
   Если `plugins` отсутствует, создайте её. При обновлении замените старую папку целиком.
4. Проверьте конечный путь `plugins\ozk-donations\ozk-donations.dll`. Папку `data` и DLL рядом с ним оставьте вместе; лишней папки с названием архива быть не должно.
5. Запустите OBS и откройте **Док-панели → OZK Donations**. Подключите DonationAlerts или DonatePay в шестерёнке. [Как работает подключение](../README.md#подключение).

OZK Donations работает и без OZK Notify. Если оба плагина установлены под одной учётной записью Windows, Donations может использовать сохранённый вход Notify; доступ к старой истории DonationAlerts разрешается отдельно в Donations.

Если панели нет в меню, проверьте конечный путь DLL и версию OBS. Затем откройте **Справка → Файлы журнала → Просмотреть текущий журнал** и найдите `ozk-donations` или `Failed to load`. Пришлите эти строки для диагностики.
