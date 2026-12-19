# Exemplo 2 — avatar de finanças pessoais (fictício)

> Execução de exemplo do `*criar-avatar`, do `*take` sem fala e da `*serie`. A avatar é inventada para este exemplo e não se baseia em nenhuma pessoa real.

## Briefing que a pessoa mandou

"Avatar de finanças para mulheres que estão começando a organizar o dinheiro. Uns 40 anos, cara de quem já passou aperto e saiu. Nada de terno, nada de escritório chique."

## Ficha de identidade (resumo)

| Campo | Valor |
|---|---|
| Nicho / público / tom | finanças pessoais / mulheres 30-50, classe C / amiga que já passou aperto |
| Idade aparente | 41 |
| Fenótipo | brasileira negra de pele clara (decidido pelo diretor) |
| Pele | média, subtom neutro, linhas finas ao redor dos olhos |
| Rosto | redondo, bochechas cheias |
| Olhos | castanho-médios, levemente caídos |
| Cabelo | crespo 4A, volume médio, preso com uma presilha de tartaruga atrás |
| Marcas únicas | pinta pequena na bochecha, lado esquerdo do quadro (decidido pelo diretor) |
| Acessório fixo | óculos de armação fina dourada |
| Trava de cor | neutral white balance, muted natural colors, no orange cast, no HDR, no filter |

**Identity lock**

```
Identity lock: 41-year-old Black Brazilian woman with light brown skin, neutral undertone, visible pores and fine lines around the
eyes, round face with full cheeks, medium brown slightly downturned eyes, thin gold-rimmed glasses, 4A coily hair with medium volume
held back with a tortoiseshell clip. Small mole on the cheek on the left side of the frame. Light everyday makeup only.
Do not beautify, slim or change the face in any way.
Color: neutral white balance, muted natural colors, no orange cast, no HDR, no filter.
```

## Take sem fala (`*frame` + `*frame-final` + `*take`)

**Location plate** (sem pessoa): `Empty small kitchen table by a window on the right side of the frame, a closed notebook and a calculator on the table, morning daylight, vertical 9:16, deep focus, neutral white balance, no HDR, no filter.`

**Still** (anexo: `ref-v1`; papel "environment": o location plate):

```
[BLOCK 1] In a silent candid moment. Preserve exactly the identity of the person in the first attached image. {Identity lock}
[BLOCK 2] Wardrobe: mustard knit cardigan over a white t-shirt. Setting: match the second attached image exactly.
Light: morning daylight from the window on the right side of the frame; the light on the face matches it.
Pose: sitting at the table, both hands resting on the closed notebook, looking down at it.
Camera: vertical 9:16, phone resting on the table across from her, deep focus, auto exposure.
Framing: medium close-up from the waist up; about 18% calm space at the top.
[BLOCK 3] Real skin texture, pores and fine lines; real knit texture; five fingers on each hand; slight phone sensor noise.
No beauty filter, no airbrushed skin, no studio lighting, no ring light, no bokeh, no HDR. The phone that films is never visible.
[BLOCK 4] Character consistency: identical face, identical mole on the left side of the frame, identical glasses;
only wardrobe, environment and pose change.
```

**Frame final** (anexos: still aprovado + `ref-v1`): mesma cena, ela levanta o olhar para a lente, olhos abertos, pinta nítida, mãos paradas no caderno.

**Take** (modo início + fim, 8 s):

```
In a silent candid moment. The woman from the first frame, identical face, slowly lifts her eyes from the notebook to the lens
and gives a small closed-mouth smile. Static phone camera, no camera movement, no zoom, deep focus.
The notebook and the calculator stay exactly where they are; they do not appear, disappear or change shape or color.
Her hands stay resting on the notebook. Eyes stay open at the end. Natural blinking only. Five fingers on each hand.
No background sounds at all. No music. No other people. The phone that films is never visible.
Same light and colors as the first frame: neutral white balance, no HDR, no filter.
```

## Série (`*serie 3 looks`)

Cada um edita o **still aprovado**, nunca o look anterior:

1. `Edit the attached image. Change only the clothes to: a plain navy blouse with short sleeves. Keep exactly the same face, the same mole on the left side of the frame, the same glasses, hair, pose, setting, light and framing. Do not beautify, slim or change the face in any way.`
2. Igual, com `a light grey hoodie`.
3. Igual, com `a green linen shirt with rolled sleeves`.

## QC

Aplicar `checklists/six-keyframe-qc.md`. Pontos de atenção: os óculos não podem sumir nem mudar de armação; a calculadora não pode aparecer na mão dela; a pinta não troca de lado.
