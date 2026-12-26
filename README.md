# Fake Contacts Generator
Офлайн-генератор тестовых контактов (Android 6.0+). Интерфейс на английском.

## Сборка с телефона
1. Создайте на GitHub публичный репозиторий.
2. Add file → Create new file, имя `.github/workflows/build.yml`, вставьте содержимое build.yml, Commit.
3. Add file → Upload files, загрузите FakeContacts.zip, Commit.
4. Дождитесь зелёной сборки во вкладке Actions и скачайте app-debug.apk из Releases.

## Использование
Generate → Export VCF или Add to Contacts → Delete generated.
Перед добавлением отключите синхронизацию контактов.

## Ограничения
- Метка в Notes должна остаться без изменений, иначе контакт не удалится.
- Контакты из импортированного VCF несут ту же метку и тоже будут найдены.
- Debug-ключ в CI каждый раз новый: перед обновлением удаляйте старую версию.
- Нет отмены операции; при закрытии приложения список теряется.
- Release APK: добавьте секреты KEYSTORE_B64, KEYSTORE_PASSWORD, KEY_ALIAS, KEY_PASSWORD.
