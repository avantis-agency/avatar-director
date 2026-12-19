---
name: produce-avatar-take
description: "Um take de vídeo com um avatar já aprovado: still de cena em 4 blocos (e location plate), frame final para o método início+fim, prompt do take sem fala ou falado com acabamento de voz, e QC em 6 keyframes com corte antes do bug."
version: "1.0.0"
steps:
  - id: still
    agent: ultrarealistic-avatar-director
    task: write-scene-still-prompt
    creates: [still-prompt]
    on_failure: abort
  - id: closing-frame
    agent: ultrarealistic-avatar-director
    task: write-closing-frame-prompt
    requires: [still]
    creates: [closing-frame-prompt]
    on_failure: abort
  - id: take
    agent: ultrarealistic-avatar-director
    task: write-video-take-prompt
    requires: [closing-frame]
    creates: [take-prompt]
    on_failure: abort
  - id: qc
    agent: ultrarealistic-avatar-director
    task: run-avatar-visual-qc
    requires: [take]
    creates: [qc-report]
    on_failure: retry
success_indicators:
  - "o prompt do still tem 4 blocos (identidade, cena, realismo, fecho) e pede um anexo de rosto só"
  - "o prompt do frame final pede still + referência, olhos abertos e o objeto no mesmo lugar"
  - "o prompt do take tem 'No background sounds at all' e 'No music' e, se falado, uma fala começando no primeiro quadro"
  - "qc-<take>.md tem os 6 keyframes conferidos e veredito APROVADO, APROVADO COM CORTE ou REFAZER com uma correção"
on_failure: abort
---

## still

Escreva o location plate (se a cena vai virar série ou vários takes) e o still em 4 blocos com a ficha. Um anexo de rosto.

## closing-frame

Com o still aprovado, escreva o frame final: mesma cena, olhos abertos, marcas nítidas, anexos still + referência. No take falado este passo é opcional: passe direto para `take` usando o still como referência.

## take

Escreva o prompt do take (sem fala: início + fim; falado: uma fala por clipe) e, no falado, a pós e o acabamento de voz.

## qc

Extraia os 6 keyframes e confira. APROVADO COM CORTE entrega o segundo de corte. REFAZER volta ao passo de origem (`still`, `closing-frame` ou `take`) com uma correção; duas reprovações no mesmo passo recomeçam do `still`.
