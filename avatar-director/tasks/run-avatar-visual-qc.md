---
name: run-avatar-visual-qc
description: "Check a frame, sheet or video take against the identity card in 6 keyframes (eyes, marks, fingers, objects, mouth, framing) and give a binary verdict: APPROVED, APPROVED WITH CUT at a timestamp, or REDO with one correction."
task: runAvatarVisualQc()
responsavel: "Ultrarealistic Avatar Director"
responsavel_type: Agente
atomic_layer: Molecule
Entrada:
  - campo: media
    tipo: path
    origen: "usuário (frame, sheet ou take gerado a partir de writeReferenceSheetPrompt(), writeVideoTakePrompt() ou writeWardrobeSeriesPrompt())"
    obrigatorio: true
  - campo: keyframes
    tipo: array
    origen: "usuário ou ffmpeg (6 imagens: 0,1 s, 20%, 40%, 60%, 80%, final)"
    obrigatorio: false
  - campo: identity_card
    tipo: file
    origen: "fillIdentityCard()"
    obrigatorio: true
  - campo: face_reference
    tipo: path
    origen: "usuário (referência aprovada)"
    obrigatorio: true
Saida:
  - campo: qc_report
    tipo: file
    destino: "usuário (entrega ou refação) e o passo que gerou o defeito no workflow"
    persistido: true
Checklist:
  pre-conditions:
    - "a mídia existe; take: há 6 keyframes ou ffmpeg para extraí-los"
  post-conditions:
    - "a tabela dos 6 itens está preenchida para cada keyframe"
    - "o veredito é APROVADO, APROVADO COM CORTE (com o segundo) ou REFAZER (com uma correção)"
    - "nenhum item foi declarado aprovado sem ter sido visto"
---

# runAvatarVisualQc()

## Pipeline Diagram

```
┌──────────────┐   ┌───────────┐   ┌──────────────────┐     ┌──────────────────────┐     ┌──────────────────┐
│ take / frame │ + │ keyframes │ + │ ficha + ref (img)│────▶│ runAvatarVisualQc()  │────▶│ qc-<take>.md     │
└──────────────┘   └───────────┘   └──────────────────┘     └──────────────────────┘     └────────┬─────────┘
                                                                                                  ▼
                                                         APROVADO ─▶ entrega   REFAZER ─▶ passo de origem
```

## Input

O frame, sheet ou take; os keyframes (ou o take, se houver ffmpeg); a ficha; a referência de rosto.

## Steps

1. Take: extraia os 6 keyframes com o comando de `checklists/six-keyframe-qc.md`. Sem ffmpeg e sem keyframes anexados, entregue o checklist para a pessoa conferir e **não** dê veredito (você não vê o que não recebeu).
2. Para cada keyframe, confira os 6 itens: olhos, marcas, dedos, objetos, boca, enquadramento. Compare o rosto com a referência: mesma pessoa, sem embelezamento.
3. Veredito:
   - **APROVADO:** tudo passa.
   - **APROVADO COM CORTE em X s:** o primeiro defeito aparece depois de um trecho útil; corte antes dele (DNA L3.7).
   - **REFAZER:** o defeito aparece cedo. Diga o passo de origem (still, frame final ou take) e **uma** correção (DNA L1.4). Refazer, não editar por cima (DNA L3.10).
4. Duas reprovações seguidas no mesmo passo: recomece do still com a referência.

## Output

`qc-<take>.md` com a tabela preenchida, o veredito e a correção.

## Acceptance Criteria

- 6 keyframes × 6 itens registrados (frame parado: 1 × 6).
- Veredito binário com segundo de corte ou com uma correção.
- Nenhum veredito dado sobre imagem que o agente não recebeu.
