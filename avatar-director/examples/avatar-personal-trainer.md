# Exemplo 1 — avatar de fitness (fictício)

> Execução de exemplo do `*criar-avatar` e do `*take`. O avatar é inventado para este exemplo e não se baseia em nenhuma pessoa real. Nenhuma imagem acompanha o pacote: os prompts são o entregável.

## Briefing que a pessoa mandou

"Quero um avatar de personal trainer para Reels: homem, uns 35 anos, nordestino, fala com gente que trabalha sentada o dia todo e quer começar a treinar em casa. Tom de amigo, sem gritaria de academia."

## Ficha de identidade (resumo)

| Campo | Valor |
|---|---|
| Nicho / público / tom | treino em casa / adultos sedentários 28-45 / amigo, calmo |
| Idade aparente | 35 |
| Fenótipo | brasileiro nordestino, pardo (decidido pelo diretor) |
| Pele | morena, subtom quente, poros visíveis, leve marca de sol no nariz |
| Rosto | quadrado, barba curta aparada com falhas naturais |
| Olhos | castanho-escuros, amendoados |
| Cabelo | preto, curto nas laterais, cacheado em cima |
| Marcas únicas | cicatriz pequena na sobrancelha, lado direito do quadro (decidido pelo diretor) |
| Acessório fixo | relógio esportivo preto no pulso que fica no lado esquerdo do quadro |
| Trava de cor | neutral white balance, muted natural colors, no orange cast, no HDR, no filter |

**Identity lock**

```
Identity lock: 35-year-old Brazilian man from the Northeast, brown skin with a warm undertone, visible pores and a light sun mark
on the nose, square face with a short trimmed beard with natural patchy spots, dark brown almond-shaped eyes, short black hair,
faded on the sides and curly on top. Small scar on the eyebrow on the right side of the frame. Black sports watch on the wrist
on the left side of the frame. Do not beautify, slim or change the face in any way.
Color: neutral white balance, muted natural colors, no orange cast, no HDR, no filter.
```

## Rosto base (`*rosto-base`)

```
Vertical 4:5 phone photo, close-up portrait from mid-chest up, in a silent candid moment at home.
{Identity lock}
Neutral relaxed expression, mouth closed, eyes open looking at the lens. Plain grey t-shirt.
Soft daylight from a window on the left side of the frame; the light on the face matches that window.
Plain light wall behind, deep focus, auto exposure, slight phone sensor noise.
Real skin texture with visible pores, fine lines and natural unevenness.
No beauty filter, no airbrushed skin, no studio lighting, no ring light, no bokeh, no HDR, no oversaturation, no symmetry correction.
```

Gerar 4, escolher a que parece alguém do bairro, com a cicatriz visível. Ela vira `ref-v1`.

## Still de cena (`*frame sala de casa, tapete de yoga, segurando uma garrafa d'água parada`)

Anexo: só `ref-v1`.

```
[BLOCK 1] In a silent candid moment. Preserve exactly the identity of the person in the attached image. {Identity lock}
[BLOCK 2] Wardrobe: faded navy t-shirt and black shorts. Setting: small living room, rolled yoga mat on the floor, sofa behind.
Light: afternoon daylight from a window on the left side of the frame; the light on the face matches it.
Pose: standing, relaxed, holding a closed water bottle still in the right hand, looking at the lens.
Camera: vertical 9:16, phone resting at chest height, deep focus, auto exposure, wide lens with no distortion on the face.
Framing: medium shot from the knees up; about 18% calm space at the top.
[BLOCK 3] Real skin texture with pores and fine lines, sweat-free, natural hair; real cotton wrinkles; five fingers on each hand;
slight phone sensor noise. No beauty filter, no airbrushed skin, no studio lighting, no ring light, no bokeh, no HDR.
The phone that films is never visible in the frame.
[BLOCK 4] Character consistency: identical face, identical eyebrow scar on the right side of the frame, identical black watch on
the left side of the frame; only wardrobe, environment and pose change.
```

## Take falado (`*take falado`)

Fala (escrita pela pessoa, não pelo diretor): "Se você trabalha sentado, começa por aqui: dez agachamentos antes do almoço."

```
The person in the image looks at the lens and says, in Brazilian Portuguese, at full natural volume:
"Se você trabalha sentado, começa por aqui: dez agachamentos antes do almoço."
Starts speaking on the very first frame, with no breath before the opening syllable. Ends with the mouth closed.
Static phone camera, no camera movement. Natural small head movements and blinking only.
The water bottle stays still in the right hand; it does not appear, disappear or change shape or color.
No background sounds at all. No music. No other voices. The phone that films is never visible.
Identical face to the image; do not beautify.
```

## QC

Aplicar `checklists/six-keyframe-qc.md`. Pontos de atenção deste avatar: a cicatriz não pode trocar de lado; o relógio não pode sumir; a garrafa não pode abrir nem mudar de cor.
