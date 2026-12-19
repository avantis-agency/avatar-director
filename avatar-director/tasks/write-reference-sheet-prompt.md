---
name: write-reference-sheet-prompt
description: "Write the 3-panel reference sheet prompt on #808080 grey (large 3/4 close-up at 60% of the frame, full body front, full body back with the face blurred) from the approved face reference."
task: writeReferenceSheetPrompt()
responsavel: "Ultrarealistic Avatar Director"
responsavel_type: Agente
atomic_layer: Atom
Entrada:
  - campo: face_reference
    tipo: path
    origen: "usuário (ref-v1 escolhida a partir de writeBaseFacePrompt())"
    obrigatorio: true
  - campo: identity_card
    tipo: file
    origen: "fillIdentityCard()"
    obrigatorio: true
Saida:
  - campo: sheet_prompt
    tipo: file
    destino: "usuário (gerador de imagem) e runAvatarVisualQc()"
    persistido: true
Checklist:
  pre-conditions:
    - "existe uma referência de rosto aprovada (ref-v1 ou posterior)"
  post-conditions:
    - "o sheet tem exatamente 3 painéis em fundo cinza #808080"
    - "o rosto aparece nítido em um painel só"
    - "o prompt pede para anexar só a referência de rosto"
---

# writeReferenceSheetPrompt()

## Pipeline Diagram

```
┌──────────────┐   ┌──────────────────┐     ┌──────────────────────────────┐     ┌───────────────────────────┐
│ ref-v1 (img) │ + │ ficha-<avatar>.md│────▶│ writeReferenceSheetPrompt()  │────▶│ prompts-<avatar>-sheet.md │
└──────────────┘   └──────────────────┘     └──────────────────────────────┘     └─────────────┬─────────────┘
                                                                                               ▼
                                                                                   runAvatarVisualQc()
```

## Input

A referência de rosto aprovada e a ficha.

## Steps

1. Explique em uma frase por que são 3 painéis e não 24: com muitos painéis o rosto varia; o rosto precisa existir num lugar só (DNA L2.2).
2. Escreva o prompt (anexo: só a referência de rosto):

```
Preserve exactly the identity of the person in the attached image.
{{Identity lock}}
Character reference sheet, exactly 3 panels side by side on a flat solid #808080 grey background, no text, no labels:
Panel 1 (60% of the sheet width): large 3/4 close-up of the face and shoulders, eyes open, mouth closed, neutral expression.
Panel 2: full body standing, front view, arms relaxed, wearing {{roupa base}}.
Panel 3: full body standing, back view, same clothes, face not visible.
Even soft light, no shadows on the background, real skin texture, five fingers on each hand.
Do not beautify, slim or change the face in any way.
```

3. Diga para conferir o sheet com o QC antes de usá-lo como referência de vídeo.

## Output

`prompts-<avatar>-sheet.md`.

## Acceptance Criteria

- 3 painéis, fundo `#808080`, close 3/4 ocupando 60%, frente e costas.
- O rosto só aparece nítido no painel 1.
- O prompt pede um anexo só: a referência de rosto.
