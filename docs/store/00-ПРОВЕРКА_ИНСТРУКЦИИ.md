# Проверка файла «Инструкция для сторов.pdf»

Краткий вердикт: **общая схема магазинов (аккаунты, скрины, Privacy URL, AAB, TestFlight) верна, но путь упаковки для этого репозитория — неверный.**

## Что в PDF не соответствует проекту Taily

| Утверждение в PDF | Как на самом деле |
| --- | --- |
| Обернуть JS в **Capacitor** → `ios/` / `android/` | Проект уже **Expo + React Native**, не «сайт в WebView». Нужен **EAS Build**, не Capacitor. |
| `webDir: dist`, Vite/Next/Nuxt | Сборка нативного клиента: `eas build`. Веб-PWA (`npm run build:web`) — отдельно, для Pages. |
| Добавить Capacitor push/haptics «чтобы пройти 4.2» | В приложении уже нативные API: геолокация, камера/галерея, микрофон, шаринг. Этого достаточно по смыслу 4.2; Capacitor-плагины не нужны. |
| Подпись Android через ручной `keytool` + `build.gradle` | Для Expo ключи обычно ведёт **EAS Credentials** (`eas credentials` / managed). Ручной keystore — опционально. |
| Bundle ID из `capacitor.config.ts` | Bundle / package уже заданы в `app.json`: **`com.hvostik.app`**. |

## Что в PDF верно и можно использовать

- Нужны аккаунты Apple Developer ($99/год) и Google Play ($25 один раз).
- Для новых личных аккаунтов Google — closed testing ≥ 12 тестировщиков / 14 дней до Production.
- Обязательны **Privacy Policy URL**, support URL, иконка, скриншоты.
- Google Play для новых приложений принимает **AAB**, не APK.
- После загрузки iOS — TestFlight → Submit for Review.

## Правильный путь для этого репо

См. [PUBLISH_EXPO_EAS.md](./PUBLISH_EXPO_EAS.md) и папку **`store-upload/`** (готовые файлы для консолей).

## Блокеры до «можно в Production без оговорок»

1. Вход сейчас с **демо-кодом** `111111`, письма не уходят — в Review Notes нужно явно указать демо-аккаунт; для Production лучше настоящий OTP.
2. Аккаунты приложения в основном **локальные**; чат — на Render Free (может «засыпать»).
3. Имя в сторе / UI: **Taily** (в `app.json` выровнено под Taily; bundle остаётся `com.hvostik.app`).
4. Пока нет подписанных `.ipa` / `.aab` без `eas login` и оплаченных аккаунтов разработчика.
