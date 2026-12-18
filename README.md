# ToDo · Flutter task manager

Create tasks, organize them into groups and mark completed items. The app uses GetX for routing and GetStorage for local storage.

## Run on Android

Use a Flutter SDK bundled with **Dart >=2.19.6 and <3.0.0**, as specified in [pubspec.yaml](pubspec.yaml). Check the bundled Dart version with `flutter --version`. Start an Android emulator or connect a device with USB debugging enabled.

```sh
git clone https://github.com/amin-dmi/ToDo.git
cd ToDo
flutter pub get
flutter devices
flutter run
```

If dependency resolution reports a Dart version conflict, select a compatible release from the [Flutter SDK archive](https://docs.flutter.dev/install/archive). If multiple devices are listed, use `flutter run -d DEVICE_ID` with the ID from `flutter devices`.

## راهنمای فارسی

در این اپ می‌توانید کارها را اضافه و حذف کنید، آن‌ها را در گروه‌ها قرار دهید و کارهای انجام‌شده را علامت بزنید.

برای اجرا روی اندروید، نسخه‌ای از فلاتر را نصب کنید که همراه دارت ۲٫۱۹٫۶ یا بالاتر از شاخهٔ ۲ عرضه شده باشد. این نسخه از پروژه با دارت ۳ سازگار نیست. شبیه‌ساز را روشن کنید یا گوشی را وصل کنید، سپس دستورهای بالا را به‌ترتیب اجرا کنید.
