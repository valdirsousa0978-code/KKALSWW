# SomApp

App Android que, ao abrir, mostra uma imagem e toca o som embutido (res/raw/som.mp3).

## Como gerar o APK (sem instalar nada)

1. Crie um repositório no GitHub e envie todo o conteúdo desta pasta.
2. Abra a aba **Actions**. O workflow "Build APK" roda sozinho (ou clique em "Run workflow").
3. Ao terminar, baixe o artefato **SomApp-apk** (contém `app-debug.apk`).
4. Passe o APK para o celular e instale (permita "fontes desconhecidas").

## Como gerar no seu computador

Com Android Studio: File > Open nesta pasta > Build > Build APK(s).
Ou, com Gradle 8.7+, JDK 17 e Android SDK 34: `gradle assembleDebug`
(APK em `app/build/outputs/apk/debug/app-debug.apk`).

