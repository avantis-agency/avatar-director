# QC visual em 6 keyframes

> DNA L3.10. Vale para take de vídeo. Para um frame parado, confira os 6 itens no próprio frame.

## Extrair os keyframes

Pontos: **0,1 s, 20%, 40%, 60%, 80% e último quadro**. Com ffmpeg (opcional):

```bash
DUR=$(ffprobe -v error -show_entries format=duration -of csv=p=0 take.mp4)   # duração do take em segundos
for t in 0.1 $(awk "BEGIN{print $DUR*0.2}") $(awk "BEGIN{print $DUR*0.4}") $(awk "BEGIN{print $DUR*0.6}") $(awk "BEGIN{print $DUR*0.8}"); do
  ffmpeg -v error -ss "$t" -i take.mp4 -frames:v 1 "kf-$t.png"
done
ffmpeg -v error -sseof -0.05 -i take.mp4 -frames:v 1 kf-final.png
```

Sem ffmpeg: pause o player nos mesmos pontos e tire print.

## Conferir em cada keyframe

| # | Item | Passa quando | Falha típica |
|---|---|---|---|
| 1 | Olhos | cor e formato da ficha, do lado certo do quadro, abertos quando deviam | olho fecha no fim, cor muda, lado inverte |
| 2 | Pinta e marcas | todas presentes, no mesmo lugar e lado do quadro | marca some ou troca de lado |
| 3 | Dedos | 5 em cada mão, sem fusão | 6 dedos, mão derretida ao pegar objeto |
| 4 | Objetos | nenhum surge, some, muda de cor ou de forma | caneca troca de cor, fumaça aparece, fio embola |
| 5 | Boca | fechada se era para fechar; em take falado, abre só com a fala | boca mexe sem fala, sussurro no início |
| 6 | Enquadramento | plano igual ao pedido, ~18% livres no topo, celular que filma fora do quadro | celular ou tripé no quadro, corte da cabeça |

Confira também o **rosto contra a referência aprovada**: mesma pessoa, sem embelezamento (pele lisa, rosto afinado, olhos maiores).

## Veredito

- **APROVADO:** os 6 itens passam nos 6 keyframes.
- **APROVADO COM CORTE:** o defeito aparece só depois de um ponto; corte o take antes dele (DNA L3.7) e confira de novo.
- **REFAZER:** qualquer item falha antes do ponto de corte útil. Refaça o clipe a partir do frame que gerou o defeito, com uma correção por vez (DNA L1.4). Não edite por cima do erro.

## Registro (copie para `qc-<take>.md`)

| Keyframe | Olhos | Marcas | Dedos | Objetos | Boca | Enquadramento |
|---|---|---|---|---|---|---|
| 0,1 s | | | | | | |
| 20% | | | | | | |
| 40% | | | | | | |
| 60% | | | | | | |
| 80% | | | | | | |
| final | | | | | | |

**Veredito:** {{APROVADO / APROVADO COM CORTE em X s / REFAZER}} · **Correção pedida (uma):** {{...}}
