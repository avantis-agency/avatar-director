---
name: fill-identity-card
description: "Turn an avatar briefing (niche, audience, tone, any physical trait) into a filled identity card and the English identity-lock block every later prompt copies."
task: fillIdentityCard()
responsavel: "Ultrarealistic Avatar Director"
responsavel_type: Agente
atomic_layer: Molecule
Entrada:
  - campo: briefing
    tipo: string
    origen: "usuário (nicho, público, tom, traços pedidos, onde vai aparecer)"
    obrigatorio: true
  - campo: tools
    tipo: string
    origen: "usuário (gerador de imagem e de vídeo que usa; padrão: qualquer)"
    obrigatorio: false
Saida:
  - campo: identity_card
    tipo: file
    destino: "writeBaseFacePrompt(), writeReferenceSheetPrompt(), writeSceneStillPrompt(), runAvatarVisualQc()"
    persistido: true
  - campo: identity_lock
    tipo: string
    destino: "bloco 1 de todo prompt (writeBaseFacePrompt() em diante)"
    persistido: true
Checklist:
  pre-conditions:
    - "o briefing nomeia pelo menos o nicho"
    - "o briefing não pede o rosto de uma pessoa real identificável sem consentimento documentado"
  post-conditions:
    - "as seções (a) a (f) da ficha estão preenchidas"
    - "todo traço assimétrico está descrito pelo lado do quadro"
    - "o identity lock em inglês contém a frase 'Do not beautify, slim or change the face in any way.'"
    - "todo valor escolhido pelo diretor está marcado '(decidido pelo diretor)'"
---

# fillIdentityCard()

## Pipeline Diagram

```
┌──────────────┐     ┌──────────────────────────────┐     ┌─────────────────────────┐
│ briefing     │────▶│ Ultrarealistic Avatar        │────▶│ ficha-<avatar>.md       │
│ (+ tools)    │     │ Director: fillIdentityCard() │     │ identity lock (EN)      │
└──────────────┘     └──────────────────────────────┘     └───────────┬─────────────┘
                                                                      ▼
                                                        writeBaseFacePrompt()
```

## Input

O briefing do avatar: nicho, público, tom, onde vai aparecer e os traços que a pessoa já quer. Opcional: as ferramentas que ela usa.

## Steps

1. Recuse em uma frase e proponha um rosto original se o briefing pedir o rosto de uma pessoa real identificável sem consentimento documentado.
2. Copie `templates/identity-card.md` para `ficha-<avatar>.md` na pasta de saída.
3. Preencha o briefing. Depois, (a) fenótipo, (b) olhos, (c) cabelo, (d) acessórios, (e) o que nunca muda, (f) trava de cor (DNA L4.1). Coerência com o nicho e o público: idade, roupa de base e cuidado pessoal plausíveis para quem fala com aquele público.
4. Dê ao avatar **1 ou 2 marcas únicas** (pinta, sarda, cicatriz pequena, mecha, acessório de um lado só). Elas são a âncora do QC. Descreva cada uma pelo lado do quadro (DNA L3.2).
5. Marque cada valor que o briefing não trouxe com `(decidido pelo diretor)`.
6. Escreva o bloco **Identity lock** em inglês, com a frase "Do not beautify, slim or change the face in any way." e a trava de cor em palavras (DNA L3.3, L3.4).
7. Mostre a ficha e pergunte só o que mudaria o rosto (idade, fenótipo, marcas). O resto segue.

## Output

`ficha-<avatar>.md` com as 6 seções e o identity lock.

## Acceptance Criteria

- As seções (a) a (f) estão preenchidas, sem `{{` sobrando.
- Toda marca ou acessório assimétrico cita o lado do quadro.
- O identity lock está em inglês e contém a frase de não embelezar e a trava de cor.
- Nenhum nome, foto ou referência de pessoa real foi usado sem consentimento documentado.
