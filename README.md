# Hábitos Diários

Android sample application built with Megalodonte's native UI components. It lets you add, mark or unmark, and remove daily habits. Habits are stored on the device; their completion status resets when the app starts on a different local date.

The app uses Java screens and Megalodonte's Android bridge. It does not use a WebView.

## Requirements and build

- JDK 17, Android SDK Platform 35, and an Android SDK configured for Gradle.
- Checkouts of `megalodonte-android`, `megalodonte-core`, `megalodonte-theme`, and `megalodonte-reactivity`. These framework projects are required by `settings.gradle.kts` and are not included here.

By default, Gradle looks for `megalodonte-android` at `../../framework/megalodonte-android` relative to this repository. The other three checkouts must be in `../../framework/libraries/`, each in a directory matching its project name. Alternatively, set `MEGALODONTE_ANDROID_HOME` to the `megalodonte-android` checkout; the other checkouts must then be under `../libraries/` relative to it.

From the repository root, run:

```sh
./gradlew :app:assembleDebug :app:lintDebug
```

The debug APK is produced at `app/build/outputs/apk/debug/app-debug.apk`. Open the repository in Android Studio to run it on an Android 15 (API 35) device or emulator; the app's minimum, compile, and target SDK are all 35. If Android Studio shows an import or constructor error while Gradle builds successfully, use **Sync Project with Gradle Files** to refresh the local framework modules.

## Use

Tap **Novo hábito**, enter a name, and tap **Salvar hábito** to return to the list. Enter a displayed habit number and tap **Marcar / desmarcar** or **Remover hábito**. **Voltar** and Android Back return from the form to the list. Names remain saved between app launches; completion resets when the app is next started after the local date changes.

The Java host registers `/habits` and `/new` with Megalodonte's `AndroidRouter`. Each route creates a native `ScreenComponent`; `HabitStore` shares the saved habits between them using Android `SharedPreferences`.

The project was generated with `megalodonte-cli --platform android --mode native` and then completed as a functional sample. To run the project's Gradle checks, use `./gradlew :app:assembleDebug :app:lintDebug :app:check`.

## Aviso de Propriedade Intelectual e Restrições de Uso

Este software é protegido por direitos de propriedade intelectual. Sua utilização
não implica a transferência de quaisquer direitos sobre seu código-fonte,
arquitetura, identidade visual, funcionalidades ou demais materiais que o compõem.

Salvo mediante autorização expressa do autor ou nas hipóteses permitidas pela
legislação aplicável, é estritamente proibido:

- Realizar engenharia reversa, descompilação ou desmontagem do software;
- Extrair, modificar ou reproduzir seu código-fonte indevidamente;
- Replicar, copiar, clonar ou distribuir, total ou parcialmente, seus materiais proprietários;
- Remover, alterar ou ocultar os créditos de autoria e avisos de propriedade intelectual;
- Apropriar-se de seus materiais ou reivindicar indevidamente a autoria sobre eles.

Qualquer reprodução ou utilização autorizada deverá preservar os devidos créditos
ao autor original. A simples atribuição de autoria não substitui a necessidade
de autorização prévia.

O descumprimento destas disposições poderá resultar nas medidas legais cabíveis.

### Autoria e Créditos

**Autor e desenvolvedor:** Eliezer Assunção de Paulo

**GitHub:** [eliezer-dev-software-enginner](https://github.com/eliezer-dev-software-enginner)

---

© 2026 Eliezer Assunção de Paulo. Todos os direitos reservados.
