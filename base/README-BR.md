# Spotify Larp — fork pessoal do Orpheon / Myspoti

Fork do **Orpheon / Myspoti** (`kota-zo`), licenciado sob **GPL-3.0** (veja `LICENSE`,
`THIRD_PARTY_NOTICES.md` e os avisos de copyright no código).

Base: snapshot do upstream de 2026-11-12, arquitetura 2.x — o **Web Player oficial do Spotify roda
numa WebView escondida**, com bloqueio de anúncios (`AdBlock.withoutAds` / `ControlRelay`) e engine
de áudio nativa (`NativeAudio`, ligada por padrão com fallback de 15 min para o WebView). Funciona
com conta free: toca qualquer música, pula à vontade, sem anúncio, e os plays contam normal na conta.

> Projeto pessoal, não oficial e sem vínculo com o Spotify. O nome é brincadeira.

## O que mudou neste fork

### 1.0.0-br.2 — visual próprio "Larp" + limpeza

- Nome exibido: **Spotify Larp** (mesmo `applicationId app.orpheon.br`, instala por cima sem perder login/downloads).
- Versão padrão: `1.0.0-br.2` (code 201).
- Ícone: o disco verde oficial do Spotify (`#1ED760`) com as ondas pretas, fundo preto, versão monocromática pro Material You, e splash com o disco girando.
- Look padrão novo ("Larp", o antigo Immersive reformulado): fundo grafite esverdeado `#0B100D`, cartões de vidro fosco esverdeado, accent **lima-neon `#C8F135`** e gradiente lima→amarelo, cantos 22–24dp, títulos e letras na fonte **Sora** (OFL) com **Manrope** no corpo.
- Classic e Immersive continuam disponíveis em Configurações; instalações antigas caem no look Larp uma vez (migração interna).
- pt-BR completo: 34 strings que faltavam traduzidas; resquícios "Orpheon/Myspoti" na UI trocados por "Spotify Larp" (créditos preservados no Sobre).
- Doações removidas da interface: sem linha de apoio, sem lembrete automático, sem Ko-fi/GitHub Sponsors/Discord. O "Sobre" mostra créditos ao Orpheon/Myspoti + GPL-3.0 e licença.
- Paleta de accent liberada para todos (verde, lima, azul, roxo, rosa, laranja), sem badge nem trava de "apoiador".
- Assinatura própria (`keystore/orpheonbr.jks` + `keystore/keystore.properties`), gerada localmente.
- Checagem de updates desligada por padrão (`UPDATE_REPO` vazio em builds locais).
- Em builds `debug`, o id vira `app.orpheon.br.dev` e o nome "Spotify Larp dev".

### 1.0.0-br.1 — fork inicial

- `applicationId` próprio `app.orpheon.br`, build release arm64 sem R8 (`isMinifyEnabled=false`).
- Source versionada em repositório privado; APK entregue fora do git.

## Créditos

Todo o mérito da base é de **kota-zo** e colaboradores do **Orpheon / Myspoti**
(https://github.com/kota-zo/Orpheon), e dos projetos dos quais ele deriva: **BitChord**
(`kushagrasinghx/BitChord`), **Spotui/Metrolist**, **NewPipeExtractor** e demais listados em
`THIRD_PARTY_NOTICES.md`. Fontes: **Manrope** e **Sora** sob SIL Open Font License 1.1
(`base/licenses/`). Créditos e licenças preservados.

GPL-3.0: se você distribuir este fork (ou derivados), tem que publicar o código-fonte completo
sob GPL-3.0 e manter os créditos. Close-source é violação da licença.
