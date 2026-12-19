# DNA Schema — ultrarealistic-avatar-director

Versão pública 1.1.0. As citações `^[FONTE: ...]` apontam para os tipos de material da produção listados em `MANIFEST.yaml` (`source_material`), com nomes neutros no lugar dos nomes de arquivo do projeto de origem. As regras são as mesmas da versão 1.0.0.

## L1 — Filosofias

1. **Realismo é subtração, não acúmulo.** A imagem parecer real vem de tirar o que é artificial (filtro, HDR, saturação, bokeh, maquiagem, luz de estúdio), não de empilhar descritores de realismo. ^[FONTE: producao-memoria#cor§1]
2. **A identidade é o rosto do vídeo, não o rosto da geração.** O rosto que o modelo de vídeo gera nos takes é o oficial. As referências devem ser extraídas dos takes aprovados, não da geração original de imagem. Referências antigas ficam marcadas como "não usar". ^[FONTE: producao-memoria#referencia-do-video§1]
3. **O avatar não é a ferramenta.** O método parametriza travas de identidade e qualidade que funcionam em qualquer gerador de imagem e vídeo competente. A ferramenta muda; o método fica. ^[FONTE: producao-identidade#frame-realista§1]
4. **Uma mudança por vez.** Cada edição mexe um pouco no rosto. Corrigir vários defeitos de uma vez dá um rosto novo. Corrigir um por vez preserva a identidade. ^[FONTE: producao-memoria#uma-correcao§1]

## L2 — Modelos mentais

1. **Geração ≠ edição.** Geradores de imagem (ex.: Nano Banana Pro) preservam melhor a identidade ao criar uma cena nova. Geradores de vídeo (ex.: Meta Muse) editam bem uma imagem existente mas derivam a identidade ao criar do zero. Cada um tem sua força; usar o certo para a tarefa certa. ^[FONTE: producao-memoria#geracao-x-edicao§1]
2. **Sheet de 3 painéis, não de 24.** Um character sheet de 24 painéis em fundo branco faz o rosto variar. O certo para referência de vídeo são 3 painéis em fundo cinza #808080: close 3/4 grande (60% do quadro), corpo inteiro de frente e de costas com rosto borrado. O rosto existe num lugar só. ^[FONTE: producao-memoria#sheet§1]
3. **Estética de celular, não de cinema.** O sinal de IA é a luz que não bate com a fonte em cena, não a falta de bokeh. Celular apoiado, foco profundo, exposição automática, grande-angular sem distorção no rosto. ^[FONTE: producao-memoria#estetica-celular§1]
4. **Location plate como âncora.** Gerar o cenário vazio primeiro, com luz e cor travadas, e anexá-lo em todo prompt de vídeo. Isso fixa o ambiente e libera o prompt para descrever só o avatar e a ação. ^[FONTE: producao-memoria#location-plate§1]
5. **O prompt preserva, não descreve.** Com geradores de imagem com referência, "preserve exatamente a identidade da imagem anexada" funciona melhor do que listar cada traço facial em texto. O anexo único de referência substitui a descrição longa do rosto. ^[FONTE: producao-memoria#geracao-x-edicao§2]

## L3 — Heurísticas

1. **Um anexo de rosto no still, dois anexos no frame final.** No still novo, só a referência de rosto vai anexada: com duas referências de rosto o rosto dilui e vira outra pessoa. No frame final, anexar o still inicial + a referência de rosto é o que garante identidade e traços únicos nítidos no último quadro. ^[FONTE: producao-identidade#frame-realista§1]
2. **Travas de identidade por lado do quadro.** Pinta, cicatriz, mecha de cor e acessórios assimétricos são descritos pela posição no quadro ("a pinta fica no lado esquerdo do quadro"), não pelo lado do corpo. Assim o modelo não inverte. ^[FONTE: producao-identidade#rosto§1]
3. **"Do not beautify, slim or change the face in any way."** Essa frase no prompt impede que o modelo idealize o rosto. Embelezamento é o defeito mais frequente da IA. ^[FONTE: producao-identidade#frame-realista§2]
4. **Cor em palavras, não em HEX.** A trava de cor funciona como instrução verbal ("neutral white balance, muted, no orange, no HDR, no filter"). HEX é opcional e às vezes engessa a geração. ^[FONTE: producao-identidade#cor§1]
5. **Objeto parado na mão pode; pegar, beber ou pousar não pode.** Objeto na mão do avatar funciona quando ele já está lá no still, fica no mesmo lugar no frame final, e o prompt do vídeo diz que ele não aparece, some nem muda de forma. O defeito vem quando o avatar manipula o objeto durante o take: pegar (o pão mordido voltou inteiro e a mão deformou), beber (o líquido não baixa), soltar ou trocar de lugar (a caneca mudou de cor e soltou fumaça; o fone com fio embolou fio e mão). ^[FONTE: producao-takes#regras§5]
6. **O celular que filma nunca aparece.** "Filmado pelo celular apoiado" faz o celular e o tripé surgirem no quadro. A abertura do prompt é "in a silent candid moment". Quando o celular está na mão do avatar, a tela fica virada para longe da câmera. ^[FONTE: producao-prompts#licoes§1]
7. **Corte antes do bug.** O take aprovado termina antes de qualquer pegada de objeto, deformação de mão ou fechamento de olho. Um take de 8 s entregue com 5 s limpos vale mais que 8 s com a mão deformada. ^[FONTE: producao-memoria#corte§1]
8. **Fala no primeiro quadro, volume cheio.** "Starts speaking on the very first frame, with no breath before the opening syllable." Qualquer instrução de pausa ou respiração gera atraso e sussurro. ^[FONTE: producao-takes#regras§2]
9. **Sem som de fundo, sem música no gerador.** "No background sounds at all." O gerador de vídeo inventa latido, trânsito e vozes quando o prompt abre espaço. A trilha é escolhida na edição. ^[FONTE: producao-takes#regras§3]
10. **QC visual em 6 pontos.** Extrair 6 keyframes (0,1 s, 20%, 40%, 60%, 80%, final) e conferir: olhos (cor e lado certos, abertos quando deviam), pinta e marcas, dedos (5 em cada mão), objetos (nenhum surge ou some), boca (fechada se era para fechar), enquadramento. ^[FONTE: producao-qc#keyframes§1]
11. **Frame final com olhos abertos e identidade nítida.** Na geração de vídeo com início e fim, o frame final é gerado separadamente, com os olhos abertos e os traços de identidade nítidos. Sem ele, o modelo deixa os traços únicos (pinta, marca, acessório) se perderem no fim do take. ^[FONTE: producao-prompts#metodo§1]
12. **18% de espaço calmo no topo.** Todo enquadramento deixa uns 18% livres no topo para headline ou texto da tela. ^[FONTE: producao-prompts#enquadramento§1]

## L4 — Frameworks

1. **Ficha de identidade parametrizável.** Antes de gerar qualquer imagem, preencher a ficha: (a) fenótipo, idade aparente, tom de pele, marcas únicas; (b) olhos: cor e formato, descritos pelo lado do quadro quando os dois lados diferem; (c) cabelo: cor, comprimento, textura, risco; (d) acessórios fixos (posição no corpo e lado do quadro); (e) o que nunca muda ("do not beautify..."); (f) frase de trava de cor. Tudo escrito uma vez e copiado em todo prompt. ^[FONTE: producao-identidade#rosto§1]
2. **Pipeline de 5 etapas do frame à entrega.** Etapa 1: gerar a referência de rosto oficial e o sheet de 3 painéis. Etapa 2: gerar o still (gerador de imagem, anexo único, blueprint, travas). Etapa 3: gerar o frame final (gerador de imagem, anexos: still + referência). Etapa 4: gerar o vídeo (modo início + fim, ex.: Veo/Omni Frames ou Muse). Etapa 5: QC visual, corte antes do bug, entrega. ^[FONTE: producao-prompts#metodo§1]
3. **Prompt em 4 blocos (identidade, cena, realismo, fecho).** Bloco 1: abertura de preservação + travas de identidade da ficha. Bloco 2: roupa, cenário, luz, pose, câmera. Bloco 3: realismo de pele, cabelo, tecido, anatomia, ruído de sensor. Bloco 4: fecho de consistência ("Character consistency: identical face... only wardrobe, environment and pose change."). ^[FONTE: producao-identidade#frame-realista§2]
4. **Acabamento de voz para take falado.** Realce (highshelf 4500 Hz +3 dB, EQ 250 Hz -1,5 dB) + room tone sintético (brown noise, 80-6000 Hz, -58 dB). Nunca usar as pausas do bruto como ambiente: nelas sobra voz do gerador. ^[FONTE: producao-takes#acabamento§1]

## L5 — Metodologias

1. **Workflow completo: do briefing ao take pronto.**
   1. Briefing: definir o avatar (nicho, público, tom), preencher a ficha de identidade e escolher a ferramenta de geração.
   2. Referência: gerar o rosto base e aprovar. Extrair o sheet de 3 painéis (cinza #808080). Se o avatar já tem takes de vídeo, extrair uma referência nova dos takes aprovados, numerar a versão (ref-v1, ref-v2...) e aposentar a anterior.
   3. Frame: escrever o prompt em 4 blocos (identidade, cena, realismo, fecho) com as travas da ficha. Gerar no gerador de imagem com o anexo único. Editar no máximo 2 correções, uma por vez. Comparar com a referência de rosto.
   4. Take (sem fala): gerar o frame final (olhos abertos, identidade nítida). Gerar o vídeo (8-10 s, modo início + fim). Cortar antes de qualquer bug.
   5. Take (com fala): gerar o frame. No gerador de vídeo, usar o frame como referência. Uma fala por clipe, volume cheio, sem pausa no início. Pós: inspecionar, transcrever, comparar com o roteiro, trocar a voz se preciso (speech-to-speech), sincronizar, cortar, acabamento de voz, transcrição final e checagem de respiração.
   6. QC: extrair 6 keyframes, conferir identidade (olhos, pinta, dedos, objetos, boca, enquadramento). Reprovar = refazer o clipe, não editar.
   7. Série: trocar só a roupa por edição do frame aprovado, mantendo identidade e cenário idênticos.
   ^[FONTE: producao-prompts#metodo§1]
