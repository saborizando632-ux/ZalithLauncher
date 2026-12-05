# Etapa 2 — Estrutura e inventário

## Base
- Código: ZalithLauncher/ZalithLauncher (GPL-3.0), HEAD ed8a5c8 (versão 1.4.1.4; o APK enviado era 1.4.1.2).
- Módulos Gradle: `:ZalithLauncher` (app, Kotlin+Java+NDK) e `:jre_lwjgl3glfw`.
- compileSdk/targetSdk 34, minSdk 26, NDK 25.2.9519653, AGP 8.2.2.

## Alterações feitas nesta etapa (nenhuma funcionalidade removida)
1. `applicationId` → `com.bluelauncher.app` (o namespace de código `com.movtery.zalithlauncher` foi mantido de propósito: JNI e plugins dependem dele).
2. Nome do app → "Blue Launcher", versão 1.0.0-dev.
3. Assinatura: a chave do autor original (`movtery-key.jks`) foi removida. O release usa a `debug.keystore` do repositório por padrão (assinatura estável, serve para testes, NÃO para Play Store). Para chave própria: secrets `BLUE_KEYSTORE_FILE/PASSWORD/ALIAS`.
4. Workflow `.github/workflows/build.yml` para gerar o APK no GitHub Actions.
5. NOTICE.md com créditos e licença.

## Inventário do que existe e será preservado
- **Inicialização**: MainActivity + GameService (processo do jogo), JRE 8/17/21 embutidos, LWJGL3, Caciocavallo (AWT), agentes (Fabric, patcher de libs, OptiFine renamer), patches log4j.
- **Versões/loaders** (`feature/mod/modloader`, `net/kdt/pojavlaunch/modloaders`): Vanilla, Fabric-like (Fabric/Quilt: confirmar na Etapa 7), Forge, NeoForge, OptiFine.
- **Downloads**: Modrinth e CurseForge (CurseForge exige chave própria: secret `CURSEFORGE_API_KEY`; sem ela a API do CurseForge fica desativada), modpacks.
- **Contas**: Microsoft/oficial, local/offline, login de terceiros (authlib-injector, nide8auth).
- **Telas**: Versões, Download, Mods, Arquivos, Contas, Configurações (jogo, vídeo, controles, experimental, launcher), Sobre, Controles personalizados, mouse, gamepad.
- **Renderizadores**: ver abaixo.

## Renderizadores (estado atual → alvo)
Embutidos no código (`renderer/Renderers.kt`): GL4ES, Vulkan Zink, VirGL, Freedreno, Panfrost.
Via plugin APK (`RendererPluginManager`, detecta meta-data `fclPlugin`/`zalithRendererPlugin`): o release FCLRendererPlugin oferece MobileGlues, LTW, GL4ES Plus, Legacy Holy GL4ES, ANGLE, Mesa, Freedreno, VirGL, Zink.

| Alvo | Como entra | Ponto a confirmar |
|---|---|---|
| GL4ES | embutido | — |
| Vulkan Zink | embutido | precisa de Vulkan |
| Panfrost | embutido | GPUs Mali; ver compatibilidade |
| Freedreno | embutido | GPUs Adreno |
| Mobile GLUES | plugin (MobileGlues) | qual versão fixar |
| GL4ES Plus | plugin (GL4ES.Plus.apk) | — |
| Holy GL4ES | plugin (Legacy.Holy.GL4ES.apk) | "Legacy": confirmar se é o que você quer |
| Krypton | **não encontrei no release** | pode ser o "LTW"; preciso da sua confirmação, não vou assumir |

A remoção de VirGL e dos nomes antigos da interface é feita na Etapa 4.
A lista só mostra os 8 oficiais. Plugins externos e os componentes antigos continuam no código quando forem necessários por baixo.

## Pontos de atenção encontrados
- `UrlManager.kt` aponta para repositórios do Zalith (Zalith-Info no GitHub, página de apoio do autor): será trocado/desativado, senão o Blue Launcher consulta e divulga o projeto original.
- Atualização automática (`UpdateUtils`) consulta o GitHub do Zalith: será desativada.
- Strings em 10 idiomas (`values-*`): a nova interface será em português do Brasil primeiro.
