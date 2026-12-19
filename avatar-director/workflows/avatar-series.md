---
name: avatar-series
description: "Série com o mesmo avatar: prompts de troca de roupa sobre um still aprovado, uma mudança por geração, cada look conferido no QC antes de virar take."
version: "1.0.0"
steps:
  - id: wardrobe
    agent: ultrarealistic-avatar-director
    task: write-wardrobe-series-prompt
    creates: [series-prompts]
    on_failure: abort
  - id: qc
    agent: ultrarealistic-avatar-director
    task: run-avatar-visual-qc
    requires: [wardrobe]
    creates: [qc-report]
    on_failure: retry
success_indicators:
  - "cada prompt da série muda só a roupa e parte do still aprovado"
  - "cada look tem um qc com veredito APROVADO ou REFAZER com uma correção"
on_failure: abort
---

## wardrobe

Um prompt de edição por look, sempre sobre o still aprovado. Look com cenário novo: primeiro a roupa, depois o cenário, em gerações separadas.

## qc

Confira cada look num quadro (6 itens). Os aprovados seguem para `produce-avatar-take`, a partir do passo `closing-frame`.
