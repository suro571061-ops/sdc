# РИТМ — Сборка Android APK через GitHub

В этом архиве находятся все необходимые файлы, чтобы упаковать веб-приложение **РИТМ** в настоящий Android APK через **GitHub Actions** без установки Android Studio на компьютер.

## Состав архива
- `www/index.html` — готовое веб-приложение **РИТМ** (задачи, привычки, расписание: школа, программирование 3 дня/нед, «Кираки орер», режим Шабата, финансы, дневник, таймер фокуса).
- `package.json` — зависимости Capacitor (`@capacitor/core`, `@capacitor/cli`, `@capacitor/android`).
- `capacitor.config.json` — конфигурация Android-приложения (`com.ritm.organizer`, имя `РИТМ`).
- `.github/workflows/build-apk.yml` — автоматический воркфлоу сборки APK на серверах GitHub.

## Пошаговый запуск на GitHub
1. Создайте новый репозиторий на GitHub (например, `ritm-apk`).
2. Загрузите в корень репозитория файлы и папки из этого архива:
   - `package.json`
   - `capacitor.config.json`
   - `www/index.html`
   - `.github/workflows/build-apk.yml`
3. Сделайте `push` в ветку `main` (или откройте вкладку **Actions** $ightarrow$ **Build RITM APK & Distribute** $ightarrow$ нажмите **Run workflow**).
4. После завершения сборки (обычно 3–6 минут):
   - Скачайте APK во вкладке **Actions** (раздел *Artifacts*) или во вкладке **Releases** на странице репозитория.
   - При необходимости подключите отправку APK в Telegram через Secrets (`TELEGRAM_BOT_TOKEN`, `TELEGRAM_CHAT_ID`) и переменную `SEND_TELEGRAM = true`.
