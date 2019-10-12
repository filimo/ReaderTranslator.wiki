[GitHub Makeup](https://github.com/github/markup#github-markup)

[Diagrams for documentation](https://gist.github.com/rodneyrehm/40e7946c0cff68a31cea#diagrams-for-documentation)

<img src="https://github.com/filimo/ReaderTranslator/blob/master/files/diagram-selected-text.jpg" height="500">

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


