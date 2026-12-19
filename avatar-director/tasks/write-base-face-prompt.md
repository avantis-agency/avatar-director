---
name: write-base-face-prompt
description: "Write the base-face prompt (blueprint format, identity card embedded) that produces the avatar's first face reference, plus the approval rule for picking it."
task: writeBaseFacePrompt()
responsavel: "Ultrarealistic Avatar Director"
responsavel_type: Agente
atomic_layer: Atom
Entrada:
  - campo: identity_card
    tipo: file
    origen: "fillIdentityCard()"
    obrigatorio: true
Saida:
  - campo: base_face_prompt
    tipo: file
    destino: "usuário (gerador de imagem) e writeReferenceSheetPrompt()"
    persistido: true
Checklist:
  pre-conditions:
    - "a ficha de identidade existe e o identity lock está escrito"
  post-conditions:
    - "o prompt está em inglês e traz o identity lock copiado sem mudança"
    - "o prompt tem lista negativa de embelezamento e luz de estúdio"
    - "o arquivo diz quantas variações gerar e como escolher a referência"
---

# writeBaseFacePrompt()

## Pipeline Diagram

```
┌──────────────────┐     ┌────────────────────────────────┐     ┌──────────────────────────┐
│ ficha-<avatar>.md│────▶│ writeBaseFacePrompt()          │────▶│ prompts-<avatar>-rosto.md│
└──────────────────┘     └────────────────────────────────┘     └────────────┬─────────────┘
                                                                             ▼
                                             gerador de imagem ─▶ ref-v1 ─▶ writeReferenceSheetPrompt()
```

## Input

A ficha de identidade com o identity lock.

## Steps

1. Monte o prompt de rosto base em formato blueprint:

```
Vertical 4:5 phone photo, close-up portrait from mid-chest up, in a silent candid moment at home.
{{Identity lock}}
Neutral relaxed expression, mouth closed, eyes open looking at the lens.
Soft daylight from a window on the {{lado}} side of the frame; the light on the face matches that window.
Plain light wall behind, deep focus, auto exposure, slight phone sensor noise.
Real skin texture with visible pores, fine lines and natural unevenness; natural hair flyaways.
No beauty filter, no airbrushed skin, no makeup beyond light everyday makeup, no studio lighting,
no ring light, no bokeh, no HDR, no oversaturation, no symmetry correction.
```

2. Peça **4 variações** e escolha a referência pela regra: a que parece mais com alguém que você cruzaria na rua, com as marcas únicas visíveis e sem embelezamento. Não misture traços de duas variações (isso cria uma terceira pessoa).
3. Se nenhuma serve, corrija **um** traço no prompt por vez e gere de novo (DNA L1.4).
4. Nomeie a escolhida `ref-v1` e registre na tabela de referências da ficha.

## Output

`prompts-<avatar>-rosto.md` com o prompt, a regra de escolha e o espaço para registrar a `ref-v1`.

## Acceptance Criteria

- O prompt está em inglês e o identity lock aparece igual ao da ficha.
- A lista negativa inclui beauty filter, airbrushed, studio lighting, ring light, bokeh e HDR.
- O arquivo diz para gerar 4 variações, escolher uma e não misturar traços.
