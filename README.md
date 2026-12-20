# Trivia

Flutter quiz interface with category and question models. The configuration screen lives in `lib/presentation/screens/trivia_config_screen.dart`. Service contracts are in `lib/domain/services/` and the API adapters in `lib/infrastructure/trivia/`.

## Development

Use Flutter with Dart 3.1.2 or newer within the Dart 3 line. Connect a device or start an emulator, then run the following commands from the repository root.

```sh
flutter pub get
flutter analyze
flutter run
```

Open the configuration screen and check that the category selector loads. For network issues, inspect the endpoint configuration under `lib/infrastructure/trivia/config/` and the response models under `lib/infrastructure/trivia/models/`.
