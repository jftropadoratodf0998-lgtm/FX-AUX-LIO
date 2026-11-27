# Auxílio FX — App Android nativo

App Android que abre o Auxílio FX em tela cheia, mantém o painel flutuante sobre outros apps
e aplica ajustes de sistema pelo Shizuku (sem cabo e sem ADB no PC).

## O que já vem pronto

- WebView em tela cheia apontando para https://auxilio-fx-pro.base44.app
- Painel flutuante (SYSTEM_ALERT_WINDOW) com os botões Sensi 100%, Otimizar, Abrir FF e Fechar
- Ponte JavaScript `AndroidFx` (overlay, shizukuStatus, requestShizuku, runCommand, boostSensi, optimize, openGame)
- Integração Shizuku (dev.rikka.shizuku) com execução de comandos de shell
- Workflow do GitHub Actions que compila o APK sozinho e publica para download

## Passo a passo: o GitHub gera o APK sozinho

1. Crie um repositório vazio no GitHub (pode ser privado).
2. Descompacte o ZIP e envie **o conteúdo** para a **raiz** do repositório
   (a pasta `app`, os arquivos `build.gradle`, `settings.gradle`, `gradle.properties`
   e a pasta oculta `.github`). A pasta `.github` é a que liga a automação.
3. Abra a aba **Actions**. O workflow **Build APK** roda sozinho a cada commit na main
   (ou clique em **Run workflow** para rodar na hora).
4. Quando terminar, baixe o APK em **Actions > Build APK > Artifacts > auxilio-fx-apk**.
   O arquivo dentro é o `auxilio-fx.apk`, pronto para instalar no celular.

### Gerar uma versão fixa para baixar no celular

Envie uma tag (ex.: `v1.0`) pelo site do GitHub em **Releases > Draft a new release**.
O workflow compila e anexa o `auxilio-fx.apk` na própria Release — o link de download
fica permanente e pode ser aberto direto no celular.

## Como compilar no Android Studio

1. Abra a pasta descompactada como projeto.
2. Aguarde o Gradle sincronizar (usa AGP 8.5.2, Kotlin 2.0.20, compileSdk 34).
3. Rode `./gradlew assembleDebug` ou clique em Run.

## Permissões no aparelho

- **Sobrepor outros apps**: ao abrir o painel, o Android pede a permissão de sobreposição.
- **Shizuku**: instale o Shizuku (Play Store), ative via ADB sem fio uma única vez,
  depois abra o app e toque em "Autorizar Shizuku". O app roda comandos de shell com essa permissão.

## Comandos aplicados

Sensi 100%:
```
settings put system pointer_speed 7
settings put system accelerometer_rotation 0
cmd game set --mode performance --downscale 0.85 com.dts.freefireth
```

Otimizar:
```
settings put global window_animation_scale 0.5
settings put global transition_animation_scale 0.5
settings put global animator_duration_scale 0.5
cmd power set-fixed-performance-mode-enabled true
cmd game set --mode performance --downscale 0.8 com.dts.freefireth
am kill-all
```

## Aviso

Nenhum app altera a sensibilidade interna do Free Fire nem injeta mira — isso é do jogo.
O que este app faz de verdade: painel sobre outros apps, atalhos e ajustes de sistema via Shizuku.
