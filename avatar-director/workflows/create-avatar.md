---
name: create-avatar
description: "Do briefing à referência aprovada: ficha de identidade, prompt do rosto base, sheet de 3 painéis em cinza #808080 e QC do sheet contra a ficha."
version: "1.0.0"
steps:
  - id: identity-card
    agent: ultrarealistic-avatar-director
    task: fill-identity-card
    creates: [identity-card]
    on_failure: abort
  - id: base-face
    agent: ultrarealistic-avatar-director
    task: write-base-face-prompt
    requires: [identity-card]
    creates: [base-face-prompt]
    on_failure: abort
  - id: reference-sheet
    agent: ultrarealistic-avatar-director
    task: write-reference-sheet-prompt
    requires: [base-face]
    creates: [sheet-prompt]
    on_failure: abort
  - id: qc
    agent: ultrarealistic-avatar-director
    task: run-avatar-visual-qc
    requires: [reference-sheet]
    creates: [qc-report]
    on_failure: retry
success_indicators:
  - "ficha-<avatar>.md tem as seções (a) a (f) preenchidas e o identity lock em inglês com a frase de não embelezar"
  - "o prompt do rosto base traz o identity lock igual ao da ficha e a lista negativa de embelezamento"
  - "o prompt do sheet pede exatamente 3 painéis em fundo #808080 e um anexo só"
  - "qc-sheet.md tem veredito APROVADO, ou o checklist entregue para a pessoa quando o sheet não foi anexado"
on_failure: abort
---

## identity-card

Leia o briefing e preencha `templates/identity-card.md`. Recuse rosto de pessoa real sem consentimento. Marque os valores decididos pelo diretor e pergunte só o que muda o rosto.

## base-face

Escreva o prompt do rosto base com o identity lock. A pessoa gera 4 variações e escolhe uma pela regra da task; ela vira `ref-v1`. Se nenhuma serve, uma correção por vez.

## reference-sheet

Com a `ref-v1` anexada (e só ela), escreva o prompt do sheet de 3 painéis.

## qc

Confira o sheet contra a ficha e a referência com `checklists/six-keyframe-qc.md` (um quadro). REFAZER volta para `reference-sheet` com uma correção; duas reprovações seguidas voltam para `base-face`.
