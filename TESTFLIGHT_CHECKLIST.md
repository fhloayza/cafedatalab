# CafeData Lab — Checklist TestFlight / App Store Connect

> **Nota de marca vs técnico:** el ID de proyecto de Firebase/GCP puede seguir siendo `lunaria-88381` en consola y en `firebase_options.dart`; eso **no** es branding visible. La app visible para el usuario es **CafeData Lab** (`CFBundleDisplayName`, UI, web). El **Bundle ID iOS** sigue siendo `com.lunaria.app` (no renombrar sin reconfigurar Firebase y certificados).

## Archivos modificados en el repo (referencia)

| Área | Archivos |
|------|----------|
| Versión | `pubspec.yaml` (`version: 1.0.0+2` → sube `+3`, `+4`… en cada subida a TestFlight) |
| Firebase Dart | `lib/firebase_options.dart` (`iosBundleId: com.lunaria.app`) |
| iOS identidad | `ios/Runner/Info.plist` (nombre visible **CafeData Lab**, permisos) |
| iOS Firebase | `ios/Runner/GoogleService-Info.plist` (debe coincidir con consola) |
| Xcode proyecto | `ios/Runner.xcodeproj/project.pbxproj` (Bundle ID `com.lunaria.app`, deployment 15.0, recurso plist) |
| CocoaPods | `ios/Podfile` (platform iOS 15.0) |
| Marca en UI | `lib/main.dart`, pantallas `auth/`, `producer/producer_home_page.dart` |
| Android (opcional) | `android/app/src/main/AndroidManifest.xml` (`android:label`) |

---

## Valores que debes verificar o reemplazar manualmente

### 1. Firebase Console (obligatorio si cambiaste el Bundle ID)

- Crea o edita la app **iOS** con Bundle ID exacto: **`com.lunaria.app`**.
- Descarga el **`GoogleService-Info.plist` oficial** y **sustituye** el archivo en  
  `ios/Runner/GoogleService-Info.plist`.
- Si el `GOOGLE_APP_ID` u OAuth cambian, ejecuta en Mac (recomendado):

  ```bash
  dart pub global activate flutterfire_cli
  flutterfire configure
  ```

  y vuelve a generar `lib/firebase_options.dart` y el plist para iOS.

### 2. Google Sign-In en iOS

El plist que descargas de Firebase incluye **`REVERSED_CLIENT_ID`** y **`CLIENT_ID`**.

- En **Xcode** → Runner → **Info** → **URL Types**, añade un esquema cuyo valor sea el  
  **`REVERSED_CLIENT_ID`** (p. ej. `com.googleusercontent.apps.XXXXXXXX`).
- O copia el bloque `CFBundleURLTypes` que sugiere la documentación de `google_sign_in` / Firebase  
  usando ese valor.

Sin esto, el login con Google en iOS suele fallar aunque el resto de Firebase funcione.

### 3. Apple Developer & App Store Connect

- **Bundle ID** registrado: `com.lunaria.app` (Certificates, Identifiers & Profiles).
- En **App Store Connect** → nueva app → nombre **CafeData Lab**, bundle `com.lunaria.app`.
- **Sign in with Apple** (si lo usas): en Xcode, target Runner → **Signing & Capabilities** →  
  **+ Capability** → **Sign In with Apple**. Mismo capability en el App ID del portal Apple.

### 4. Icono y capturas

- Sustituye iconos en `ios/Runner/Assets.xcassets/AppIcon.appiconset/` (y prueba en dispositivo).
- TestFlight/App Store pedirán capturas y textos de privacidad según los permisos (galería, cámara, etc.).

---

## Pasos en Mac (terminal)

Desde la raíz del proyecto Flutter:

```bash
flutter pub get
cd ios
pod install
cd ..
flutter build ios --release
```

Para generar IPA firmado (requiere certificados y perfil de distribución configurados):

```bash
flutter build ipa
```

O abre **`ios/Runner.xcworkspace`** en Xcode y usa **Product → Archive**.

---

## Pasos en Xcode

1. Abre **`Runner.xcworkspace`** (no el `.xcodeproj` solo).
2. Selecciona el target **Runner** → **Signing & Capabilities**:
   - Team de tu cuenta Apple.
   - **Bundle Identifier**: `com.lunaria.app`.
3. Comprueba **iOS Deployment Target** ≥ **15.0** (alineado con Podfile).
4. **Product → Clean Build Folder**, luego **Run** en simulador o iPhone físico.
5. Para TestFlight: **Product → Archive** → **Distribute App** → App Store Connect.

---

## Pasos en App Store Connect

1. Crea la ficha de la app (si no existe) con bundle `com.lunaria.app`.
2. En **TestFlight**, sube el build (desde Xcode Organizer o `flutter build ipa` + Transporter).
3. Completa **información de cumplimiento** (encriptación, exportación, etc.).
4. Añade **testers internos** y, si aplica, externos.
5. Cada nueva build: incrementa **`CFBundleVersion`** (en Flutter: número tras `+` en `pubspec.yaml`, p. ej. `1.0.0+3`).

---

## Compatibilidad iOS (resumen)

- **Deployment target**: **15.0** (Podfile + proyecto Xcode). Mantén Podfile y `IPHONEOS_DEPLOYMENT_TARGET` del `.pbxproj` en el mismo valor.
- **Permisos** ya declarados en `Info.plist`: galería, cámara, micrófono (por si usas video), `LSApplicationQueriesSchemes` para `url_launcher`.

---

## Errores frecuentes

| Síntoma | Qué revisar |
|---------|-------------|
| Firebase no inicia en iOS | `GoogleService-Info.plist` en el target Runner (Copy Bundle Resources), Bundle ID igual en Xcode y Firebase. |
| Google Sign-In falla | URL scheme con `REVERSED_CLIENT_ID`; plist actualizado desde consola. |
| `pod install` falla | Xcode de línea de comandos: `sudo xcode-select -s /Applications/Xcode.app` |
| Índices Firestore | No afectan compilación iOS; revisa en runtime. |

---

## Comando rápido post-clone en Mac

```bash
flutter pub get && cd ios && pod install && cd ..
```

Luego abre **`ios/Runner.xcworkspace`**.
