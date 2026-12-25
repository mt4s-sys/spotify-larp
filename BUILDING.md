# Building Orpheon BR on this phone

O projeto é o `base/` (Gradle 9.8.2, AGP 9.4.1, Kotlin 2.4.21, compileSdk 37, JDK 21).

## SDK mínimo usado (sem Android Studio)

- `platforms/android-37/android.jar` + `source.properties` extraídos de
  `https://dl.google.com/android/repository/platform-37.0_r02.zip`
  (em `~/spotify-build/android-sdk/platforms/android-37`).
- `aapt2` do Termux como override:
  `android.aapt2FromMavenOverride=$PREFIX/bin/aapt2` (em `gradle.properties` da máquina, não do repo)
- `JAVA_OPTS="-Djava.io.tmpdir=/tmp"` e o diretório `$PREFIX/tmp` criado (o `java` do Termux usa
  `/data/data/com.termux/files/usr/tmp`).
- Rodar dentro do proot: `sh $PREFIX/bin/oc-proot '...'` (o shell nativo do app não executa os
  scripts do Termux).

```bash
export JAVA_OPTS="-Djava.io.tmpdir=/tmp"
sh gradlew assembleRelease --console=plain
# APKs em app/build/outputs/apk/release/
```

A keystore de release fica em `keystore/` (`keystore.properties` aponta pra ela) e não vai na
source publicada: chave de assinatura e `local.properties` (caminho do SDK) são configs locais
da máquina de build. O `keystore/orpheonbr.jks` fica só no ambiente que gerou o APK.
