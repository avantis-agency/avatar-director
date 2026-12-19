---
name: write-scene-still-prompt
description: "Write the scene still prompt in 4 blocks (identity, scene, realism, closing) with the identity lock and a single face attachment, plus the optional empty location plate prompt."
task: writeSceneStillPrompt()
responsavel: "Ultrarealistic Avatar Director"
responsavel_type: Agente
atomic_layer: Molecule
Entrada:
  - campo: identity_card
    tipo: file
    origen: "fillIdentityCard()"
    obrigatorio: true
  - campo: face_reference
    tipo: path
    origen: "usuário (referência aprovada no workflow create-avatar)"
    obrigatorio: true
  - campo: scene_request
    tipo: string
    origen: "usuário (lugar, roupa, ação, objeto, plano)"
    obrigatorio: true
Saida:
  - campo: still_prompt
    tipo: file
    destino: "usuário (gerador de imagem), writeClosingFramePrompt() e writeWardrobeSeriesPrompt()"
    persistido: true
  - campo: location_plate_prompt
    tipo: string
    destino: "usuário (gerador de imagem) e writeVideoTakePrompt()"
    persistido: true
Checklist:
  pre-conditions:
    - "a ficha e uma referência de rosto aprovada existem"
  post-conditions:
    - "o prompt tem os 4 blocos na ordem identidade, cena, realismo, fecho"
    - "o prompt pede um anexo de rosto só"
    - "a luz tem fonte visível em cena e o celular que filma não aparece"
    - "há ~18% de espaço livre no topo do quadro"
---

# writeSceneStillPrompt()

## Pipeline Diagram

```
┌──────────────────┐   ┌───────────┐   ┌───────────────┐     ┌───────────────────────────┐     ┌────────────────────────────┐
│ ficha-<avatar>.md│ + │ ref (img) │ + │ pedido de cena│────▶│ writeSceneStillPrompt()   │────▶│ prompts-<avatar>-still.md  │
└──────────────────┘   └───────────┘   └───────────────┘     └───────────────────────────┘     └──────────────┬─────────────┘
                                                                                                              ▼
                                                                      writeClosingFramePrompt() / writeWardrobeSeriesPrompt()
```

## Input

Ficha, referência de rosto aprovada e o pedido de cena.

## Steps

1. Se a cena vai virar vídeo ou série, escreva antes o **location plate**: o cenário vazio, sem pessoa, com a mesma luz e cor (DNA L2.4).
2. Preencha `templates/four-block-prompt.md`: bloco 1 com o identity lock copiado; bloco 2 com roupa, cenário, luz com fonte em cena, pose, câmera de celular e 18% livres no topo; bloco 3 com o realismo e a lista negativa; bloco 4 com o fecho de consistência (DNA L4.3).
3. Ação: uma só. Objeto na mão só se ficar parado (DNA L3.5). Abra com "In a silent candid moment" e nunca diga "filmed by a phone" (DNA L3.6).
4. Declare o anexo: **só a referência de rosto** (DNA L3.1). Com location plate, ele entra como segunda imagem com papel "environment", nunca outra imagem de rosto.
5. Inclua a regra de correção: no máximo 2 edições no resultado, uma por vez, comparando com a referência.

## Output

`prompts-<avatar>-still-<cena>.md` com o prompt do still, o do location plate (quando houver) e os anexos.

## Acceptance Criteria

- 4 blocos na ordem certa, em inglês.
- Um anexo de rosto; nenhuma segunda imagem de rosto.
- Fonte de luz descrita na cena; celular que filma fora do quadro; ~18% livres no topo.
