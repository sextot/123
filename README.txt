ANDROID: как получить приложение (APK)

1. Зайдите на github.com, создайте аккаунт (если нет) и нажмите "New repository".
   Название любое (например dela), тип Private, нажмите "Create repository".
2. Нажмите "uploading an existing file" и перетащите в окно ВСЕ файлы из этой папки,
   кроме папки .github (её может не быть видно). Нажмите "Commit changes".
3. Если папка .github не загрузилась: Add file -> Create new file,
   в имени файла напишите:   .github/workflows/android.yml
   и вставьте туда всё содержимое файла workflow-android.yml. Commit changes.
4. Вкладка Actions -> "Build Android APK" -> Run workflow. Ждите 5-10 минут.
5. Откройте завершённый запуск, внизу в "Artifacts" скачайте dela-android-apk.
   Внутри архива app-debug.apk. Отправьте его на телефон и установите
   (разрешите установку из неизвестных источников).

ОБНОВЛЕНИЕ: замените в репозитории index.html и снова запустите Run workflow.
Файл debug.keystore не удаляйте: из-за него новая версия ставится поверх старой.
