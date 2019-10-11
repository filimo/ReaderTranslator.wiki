[Diagrams for documentation](https://gist.github.com/rodneyrehm/40e7946c0cff68a31cea#diagrams-for-documentation)

Put code below into https://sequencediagram.org
```
title This is a title

actor Pdf
actor Web
actor Safari

actor Translator
actor ReversoContext

control SpeechSynthesizer

Pdf->Translator:
Web->Translator:
Safari->Translator:

Translator->SpeechSynthesizer:
Translator->SpeechSynthesizer:by **Alt
Translator->ReversoContext:selected text\nnoReversoContext!=true

ReversoContext->SpeechSynthesizer:by **Alt
ReversoContext->Translator:by **Ctrl**\nnoReversoContext=true
```
/Users/filimo/Downloads/ReaderTranslator-SelectedText.jpg



