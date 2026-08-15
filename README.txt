LINGUAFLOW — SPCK / ANDROID — VERSÃO FUNCIONAL

Esta versão foi preparada especificamente para o WebView/Preview do SPCK.

CORREÇÕES:
- Controle de estado do SpeechRecognition.
- Solicitação explícita de acesso ao microfone quando suportada.
- Tratamento de permission denied/not-allowed.
- Tratamento de InvalidStateError.
- Parada segura do reconhecimento.
- Códigos de idioma corretos.
- Proteção contra ausência de speechSynthesis.
- Proteção do botão de voz para não quebrar o aplicativo.
- Tradução continua usando MyMemory no protótipo.

IMPORTANTE NO ANDROID:
Na primeira vez que tocar no microfone, o Android pode mostrar:
android.permission.RECORD_AUDIO
Toque em OK/Permitir. Isso é necessário para gravar áudio.

SE O SPCK PEDIR A PERMISSÃO:
1. Toque em OK/Permitir.
2. Volte para a página.
3. Toque no microfone.
4. Fale.
5. O texto aparecerá no campo original.
6. Toque em Traduzir.

PARA KODULAR:
A versão mais confiável para APK é usar o componente SpeechRecognizer/SpeechToText nativo do Kodular e enviar o texto para este HTML. Para Text-to-Speech, use o componente TextToSpeech do Kodular.

O HTML não contém chaves privadas de APIs.
