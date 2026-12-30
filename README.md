# FLUXO — Projeto A10

Aplicativo financeiro Android nativo (Kotlin + Jetpack Compose + Room).

## O que esta primeira versão implementa
- Cadastro de receitas e despesas.
- Saldo calculado automaticamente.
- Histórico de movimentações persistido localmente com Room.
- Exclusão de movimentações.
- Interface escura com identidade verde-esmeralda.
- Funciona sem internet depois de instalado.

## Gerar APK
Abra esta pasta no Android Studio e aguarde a sincronização do Gradle.
Depois use **Build > Build Bundle(s) / APK(s) > Build APK(s)**.
O APK de depuração ficará em `app/build/outputs/apk/debug/app-debug.apk`.

Também há um workflow em `.github/workflows/android-apk.yml` para compilar o APK no GitHub Actions. Faça upload deste projeto para um repositório GitHub e execute o workflow; o APK será disponibilizado como artefato.

## Observações importantes
Esta é uma primeira versão funcional, não uma versão bancária certificada. Os dados ficam em banco local Room, mas ainda não há criptografia do banco nem autenticação por PIN/biometria. Não armazene informações bancárias sensíveis nesta versão. Essas proteções devem ser implementadas e testadas antes de uso com dados financeiros importantes.
