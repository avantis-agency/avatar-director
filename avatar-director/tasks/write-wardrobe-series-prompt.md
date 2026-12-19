---
name: write-wardrobe-series-prompt
description: "Write a series of edit prompts that change only the wardrobe on an approved still, keeping face, marks, setting, light and framing identical, one change per generation."
task: writeWardrobeSeriesPrompt()
responsavel: "Ultrarealistic Avatar Director"
responsavel_type: Agente
atomic_layer: Atom
Entrada:
  - campo: approved_still
    tipo: path
    origen: "usuário (still aprovado de writeSceneStillPrompt())"
    obrigatorio: true
  - campo: looks
    tipo: array
    origen: "usuário (lista de roupas; padrão: 3 looks coerentes com o nicho)"
    obrigatorio: false
  - campo: identity_card
    tipo: file
    origen: "fillIdentityCard()"
    obrigatorio: true
Saida:
  - campo: series_prompts
    tipo: file
    destino: "usuário (gerador de imagem, modo edição) e runAvatarVisualQc()"
    persistido: true
Checklist:
  pre-conditions:
    - "existe um still aprovado no QC"
  post-conditions:
    - "cada prompt muda só a roupa"
    - "cada prompt parte do still aprovado, nunca do resultado anterior da série"
    - "cada look vai para o QC antes de virar take"
---

# writeWardrobeSeriesPrompt()

## Pipeline Diagram

```
┌───────────────┐   ┌──────────────┐     ┌──────────────────────────────┐     ┌────────────────────────────┐
│ still aprovado│ + │ lista de looks│────▶│ writeWardrobeSeriesPrompt()  │────▶│ prompts-<avatar>-serie.md  │
└───────────────┘   └──────────────┘     └──────────────────────────────┘     └──────────────┬─────────────┘
                                                                                             ▼
                                                                                 runAvatarVisualQc() (por look)
```

## Input

O still aprovado, a lista de looks (ou o nicho, para o diretor propor 3) e a ficha.

## Steps

1. Um prompt por look, sempre **editando o still aprovado** (nunca o look anterior: o erro acumula).
2. Prompt de edição:

```
Edit the attached image. Change only the clothes to: {{look — peça, cor, tecido, caimento}}.
Keep exactly the same face, the same {{marcas únicas}} on the same side of the frame, the same hair,
the same pose, the same setting, the same light and the same framing. Do not beautify, slim or change the face in any way.
Real fabric texture with natural wrinkles. Neutral white balance, no HDR, no filter.
```

3. Se o look pede outro cenário, faça primeiro a troca de roupa e depois, em outra geração, o cenário (uma mudança por vez, DNA L1.4).
4. Mande cada look para o QC antes de virar take.

## Output

`prompts-<avatar>-serie.md` com um prompt por look e a ordem de geração.

## Acceptance Criteria

- Cada prompt muda só a roupa e repete a frase de não embelezar.
- Todos partem do still aprovado.
- Cada look é encaminhado ao QC.
