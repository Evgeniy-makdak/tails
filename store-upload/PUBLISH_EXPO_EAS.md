# Публикация Taily: Expo → App Store / Google Play

Не используйте Capacitor для этого репозитория. Стек: **Expo SDK 54 + EAS**.

## 0. Что уже подготовлено в репо

Папка [`store-upload/`](../../store-upload/README.md):

- иконки 1024 / Android 512;
- скриншоты iPhone 6.7", 6.5" и Android phone;
- feature graphic для Play;
- тексты листинга RU/EN;
- черновики Data Safety / App Privacy;
- копии Privacy / Terms.

Публичные URL (после деплоя Pages):

- Privacy: https://evgeniy-makdak.github.io/tails/legal/privacy-policy.html  
- Terms: https://evgeniy-makdak.github.io/tails/legal/terms.html  
- Support: https://github.com/Evgeniy-makdak/tails  

## 1. Аккаунты

1. [Apple Developer](https://developer.apple.com/programs/) — $99/год, 2FA.
2. [Google Play Console](https://play.google.com/console) — $25 один раз.
3. [expo.dev](https://expo.dev) — аккаунт для EAS; привяжите проект.

В App Store Connect / Play Console создайте приложение с:

- **Bundle ID / package:** `com.hvostik.app`
- **Имя:** Taily

## 2. Сборка

```bash
npm install -g eas-cli
eas login
eas build:configure   # если ещё не привязан projectId

eas build --platform ios --profile production
eas build --platform android --profile production
```

Профиль `production` в `eas.json` уже собирает **AAB** для Android.

Внутренние проверки без стора:

```bash
eas build --platform android --profile preview   # APK
```

## 3. Загрузка

```bash
eas submit --platform ios --profile production
eas submit --platform android --profile production
```

Либо скачайте артефакт из expo.dev и загрузите вручную (Transporter / Play Console).

## 4. Что загрузить в формы магазинов

| Поле | Файл / значение |
| --- | --- |
| App Icon | `store-upload/icons/app-icon-1024.png` |
| iOS screenshots 6.7" | `store-upload/screenshots/ios-6.7/` |
| iOS screenshots 6.5" | `store-upload/screenshots/ios-6.5/` |
| Android phone screenshots | `store-upload/screenshots/android-phone/` |
| Play Feature Graphic | `store-upload/play/feature-graphic-1024x500.png` |
| Описание | `store-upload/listing-ru.txt` / `listing-en.txt` |
| Privacy Policy URL | ссылка выше |
| Review login | `demo@tailio.app` / код `111111` (см. Review Notes) |

## 5. Review Notes (вставить в App Store Connect)

```text
Demo login: demo@tailio.app
Verification code: 111111 (email delivery is not enabled yet; the app shows the demo code on the OTP screen).

Location: allow while-in-use to see the map marker.
Chat: connects to https://tailio-chat.onrender.com (free tier may cold-start ~30–60s).
Collar GPS is optional; without a live collar the map may show last known / empty state depending on LOCATION_MODE.
```

## 6. Google: Closed testing

Для новых личных аккаунтов: сначала Closed testing (≥12 тестировщиков, 14 дней), затем Production.
