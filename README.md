# Noah para Android

Este projeto empacota a interface web enviada do Noah em um aplicativo Android usando Capacitor.

## Gerar o APK pelo celular usando GitHub Actions

1. Crie um repositório no GitHub chamado `noah-android`.
2. Envie **todo o conteúdo desta pasta** para a raiz do repositório (incluindo `.github`).
3. Abra a aba **Actions** do repositório.
4. Entre em **Gerar APK do Noah** e toque em **Run workflow** (ou aguarde o build após enviar os arquivos).
5. Quando terminar, abra a execução e baixe o artefato **Noah-APK**.
6. Extraia o ZIP baixado e instale `app-debug.apk` no Android.

## Observações importantes

- Este é um APK de depuração para testes, não uma versão publicada na Play Store.
- A interface, o rosto, os comandos locais e a fala do navegador são mantidos conforme o HTML original.
- O reconhecimento de voz depende do suporte do Android WebView ao `SpeechRecognition`; alguns aparelhos podem não oferecer essa API dentro de APKs. Se o microfone não funcionar, será necessário integrar um plugin nativo de reconhecimento de voz.
- O HTML original solicita uma chave Gemini no próprio aparelho. Não compartilhe essa chave; para uma versão pública, o ideal é mover chamadas de IA para um servidor seguro.
- O APK ainda não inclui integração nativa com Composio. Isso será uma etapa separada.
