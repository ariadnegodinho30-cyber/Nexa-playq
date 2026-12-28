# Nexa Play — projeto inicial

Aplicativo Android em Kotlin para TV Box, com identidade visual preta e dourada.

## Funcionalidades incluídas
- Início direto, sem login ou período de teste.
- Abas Início, TV ao vivo, Filmes e Séries.
- Importação de URL M3U HTTPS.
- Reprodução com AndroidX Media3 / ExoPlayer.

## Como abrir
1. Instale o Android Studio compatível com Android Gradle Plugin 8.7.3.
2. Abra a pasta `NexaPlay` e aguarde a sincronização do Gradle.
3. Conecte uma TV Box ou inicie um emulador Android TV.
4. Selecione Build > Build APK(s).

## Limitações desta primeira versão
- Protótipo inicial: classificação de filmes/séries depende do texto `group-title` da lista.
- Alguns streams podem exigir cabeçalhos, DRM ou protocolos não incluídos nesta versão.
- O player usa formatos suportados pelo Media3.
- Use somente listas e conteúdos que você tenha direito ou autorização para acessar.
- Antes de distribuir, teste em dispositivos reais, adicione ícone/banner e configure assinatura de lançamento e política de privacidade.
