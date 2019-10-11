[Diagrams for documentation](https://gist.github.com/rodneyrehm/40e7946c0cff68a31cea#diagrams-for-documentation)

Put code below into https://sequencediagram.org
```
title This is a title 

actor Pdf
actor Web
actor Safari

actor ReversoContext
actor Translator

control SpeechSynthesizer

Pdf->Translator:
Web->Translator:
Safari->Translator:
ReversoContext->Translator:
Translator-->>ReversoContext:
Translator->SpeechSynthesizer:
```




