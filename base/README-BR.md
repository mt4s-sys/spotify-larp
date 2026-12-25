# Spotify Larp

Player de música para Android com a sua conta do Spotify. Visual próprio "Larp", em pt-BR,
sem anúncios e sem doações.

> Projeto pessoal, não oficial e sem vínculo com o Spotify. O nome é brincadeira.

## O que tem

- **Visual Larp** como padrão: fundo grafite esverdeado `#0B100D`, vidro fosco, accent
  **lima-neon `#C8F135`** com gradiente lima→amarelo, cantos 22–24dp, títulos e letras em
  **Sora** (OFL) e corpo em **Manrope**. O look Classic continua disponível em Configurações.
- **Ícone próprio**: disco verde `#1ED760` com as ondas pretas, fundo preto, versão
  monocromática pro Material You e splash animado com o disco girando.
- **Web Player oficial do Spotify** rodando numa WebView escondida, com bloqueio de anúncios
  (`AdBlock`) e engine de áudio nativa (`NativeAudio`, ligada por padrão, com fallback de 15 min
  pro WebView). Funciona com conta free: toca qualquer música, pula à vontade, sem anúncio, e os
  plays contam normal na conta.
- **pt-BR completo**, paleta de accent livre (verde, lima, azul, roxo, rosa, laranja), sem badge
  de apoiador e sem Ko-fi/Discord.
- **Sobre** com versão, créditos e licença.

## Instalação

APK release arm64-v8a na página de releases: `app.orpheon.br`, `1.0.0-br.2` (versionCode 201).
Usa o mesmo `applicationId` das versões anteriores do fork, então instala por cima sem perder
login ou downloads. Builds `debug` usam `app.orpheon.br.dev` / "Spotify Larp dev".

## Build

```sh
cd base
sh gradlew :app:assembleRelease -PappVersionName=1.0.0-br.2 -PappVersionCode=201 -Pabis=arm64-v8a
```

Requer JDK 17. O APK sai em `base/app/build/outputs/apk/release/`. Para assinar, crie
`base/keystore/keystore.properties` e o `.jks` correspondente (fora do controle de versão).

## Créditos e licença

Este projeto é software livre sob **GPL-3.0** (veja `LICENSE` e `THIRD_PARTY_NOTICES.md`).
A base do código é derivada do **Orpheon / Myspoti** (`kota-zo`,
https://github.com/kota-zo/Orpheon), e dos projetos dos quais ele deriva: **BitChord**
(`kushagrasinghx/BitChord`), **Spotui/Metrolist**, **NewPipeExtractor** e demais listados em
`THIRD_PARTY_NOTICES.md`. Os avisos de copyright e licença nos arquivos-fonte foram preservados.
Fontes: **Manrope** e **Sora** sob SIL Open Font License 1.1 (`base/licenses/`).

Se você distribuir este fork (ou derivados), tem que publicar o código-fonte completo sob
GPL-3.0 e manter os créditos e avisos de licença. Close-source é violação da licença.
