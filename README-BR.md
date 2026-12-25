# Orpheon BR — fork não oficial

Fork do **Orpheon / Myspoti** (`kota-zo`), licenciado sob **GPL-3.0** (veja `LICENSE`,
`THIRD_PARTY_NOTICES.md` e os avisos de copyright no código).

Base: snapshot do upstream de 2026-11-12, ainda na arquitetura 2.x — o **Web Player oficial do
Spotify roda numa WebView escondida** e o app desliga os *ad breaks*. Funciona com conta free:
toca qualquer música, pula à vontade, sem anúncio, e os plays contam normal na conta.

## O que mudou neste fork

- `applicationId` próprio: `app.orpheon.br` (instala ao lado do Orpheon/Myspoti original).
- Nome exibido: **Orpheon BR**.
- Versão padrão: `1.0.0-br.1` (code 200).
- Assinatura própria (`keystore/orpheonbr.jks` + `keystore/keystore.properties`), gerada localmente.
- Checagem de updates desligada por padrão (`UPDATE_REPO` vazio em builds locais).
- Em builds `debug`, o id vira `app.orpheon.br.dev` e o nome "Orpheon BR dev" (comportamento do upstream).

## Créditos

Todo o mérito da base é de **kota-zo** e colaboradores do **Orpheon / Myspoti**
(https://github.com/kota-zo/Orpheon), e dos projetos dos quais ele deriva: **BitChord**
(`kushagrasinghx/BitChord`), **Spotui/Metrolist**, **NewPipeExtractor** e demais listados em
`THIRD_PARTY_NOTICES.md`. Créditos e licenças preservados.

GPL-3.0: se você distribuir este fork (ou derivados), tem que publicar o código-fonte completo
sob GPL-3.0 e manter os créditos. Close-source é violação da licença.
