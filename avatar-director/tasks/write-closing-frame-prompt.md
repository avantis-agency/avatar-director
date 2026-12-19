---
name: write-closing-frame-prompt
description: "Write the closing frame prompt for the start+end video method: same scene as the approved still, eyes open, identity traits sharp, attachments still + face reference."
task: writeClosingFramePrompt()
responsavel: "Ultrarealistic Avatar Director"
responsavel_type: Agente
atomic_layer: Atom
Entrada:
  - campo: approved_still
    tipo: path
    origen: "usuário (still gerado com writeSceneStillPrompt() e aprovado)"
    obrigatorio: true
  - campo: face_reference
    tipo: path
    origen: "usuário (referência aprovada)"
    obrigatorio: true
  - campo: end_pose
    tipo: string
    origen: "usuário (como o take termina; padrão: mesma pose, leve mudança de olhar ou de cabeça)"
    obrigatorio: false
Saida:
  - campo: closing_frame_prompt
    tipo: file
    destino: "usuário (gerador de imagem) e writeVideoTakePrompt()"
    persistido: true
Checklist:
  pre-conditions:
    - "existe um still aprovado"
  post-conditions:
    - "o prompt pede dois anexos: still + referência de rosto"
    - "o frame final tem olhos abertos e traços únicos nítidos"
    - "objetos ficam no mesmo lugar e com a mesma forma do still"
---

# writeClosingFramePrompt()

## Pipeline Diagram

```
┌───────────────┐   ┌───────────┐     ┌──────────────────────────────┐     ┌────────────────────────────────┐
│ still aprovado│ + │ ref (img) │────▶│ writeClosingFramePrompt()    │────▶│ prompts-<avatar>-frame-final.md│
└───────────────┘   └───────────┘     └──────────────────────────────┘     └───────────────┬────────────────┘
                                                                                           ▼
                                                                             writeVideoTakePrompt()
```

## Input

O still aprovado, a referência de rosto e, opcionalmente, como o take deve terminar.

## Steps

1. Anexos, nesta ordem e com papéis: imagem 1 = still aprovado (cena, luz, roupa, objetos); imagem 2 = referência de rosto (identidade). É o único passo com dois anexos (DNA L3.1).
2. Escreva:

```
Same scene, same light, same wardrobe and same objects as image 1. Preserve exactly the identity of the person in image 2.
{{Identity lock}}
End of the moment: {{end_pose — ex.: she has turned her head slightly toward the lens}}. Eyes fully open, looking {{direção}}.
{{Marcas únicas}} sharp and visible on the same side of the frame. Mouth closed.
{{Objeto}} stays exactly where it is in image 1, same color and shape. Hands relaxed, five fingers on each hand.
Same framing, same 9:16 aspect ratio as image 1, about 18% calm space at the top.
No beauty filter, no airbrushed skin, no bokeh, no HDR. The phone that films is never visible.
Character consistency: identical face; only the pose changes slightly.
```

3. Lembre: o frame final tem a mesma proporção do still; proporções diferentes pioram a interpolação.

## Output

`prompts-<avatar>-frame-final-<cena>.md`.

## Acceptance Criteria

- Dois anexos declarados com papéis (still, referência).
- Olhos abertos, marcas únicas nítidas, objeto no mesmo lugar e cor.
- Mesma proporção do still.
