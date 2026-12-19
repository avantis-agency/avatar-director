# Avatar Director: avatares de IA que parecem gente de verdade, para qualquer nicho. Grátis.

[Português](README.md) | [English](README.en.md) | [中文](README.zh.md) | [हिन्दी](README.hi.md) | [Español](README.es.md) | [العربية](README.ar.md)

Você diz o nicho, o público e o tom. O Avatar Director devolve a ficha de identidade do avatar e todos os prompts, do rosto ao take de vídeo, com as travas que impedem o rosto de mudar e a pele de virar plástico. E confere cada take antes de você postar.

**Grátis. Funciona com o gerador que você já usa. Sem chave de API.**

```bash
npx squads add avantis-agency/avatar-director/avatar-director -y
```

---

### O avatar de IA que "quase" parece real

Você gera um rosto bonito. Na segunda imagem, já é outra pessoa. No vídeo, a pinta troca de lado, a caneca muda de cor, aparece um sexto dedo, o celular que filmava surge no quadro e a pele tem aquele brilho de filtro que entrega a máquina no primeiro segundo. Aí você empilha "ultra realistic, 8K, hyperdetailed" no prompt e fica pior.

O problema não é a ferramenta. É a falta de método: ninguém travou a identidade, ninguém tirou o que é artificial e ninguém conferiu o take quadro a quadro.

O **Avatar Director** é o mind-clone *Ultrarealistic Avatar Director* em forma de squad. Ele traz um método fechado, do briefing ao take aprovado, em que cada regra nasceu de um defeito real visto em produção.

### Para quem é

- **Criador ou marca** que quer um rosto fixo para Reels, TikTok e Shorts sem aparecer na câmera.
- **Social media e agência** que montam avatares para clientes de nichos diferentes (fitness, finanças, saúde, imobiliário, educação, beleza).
- **Infoprodutor e e-commerce** que precisam de UGC com o mesmo rosto em dezenas de cenas.
- **Quem já gera imagem e vídeo com IA** e cansou de o rosto mudar entre um take e outro.

**Não é para quem** quer roteiro, copy, edição de vídeo, clonagem de voz ou o rosto de uma pessoa real sem autorização. O Avatar Director cuida da parte visual e da identidade.

### O que você recebe

- **Ficha de identidade** do avatar, preenchida para o seu nicho: idade, fenótipo, pele, olhos, cabelo, marcas únicas e acessórios descritos pelo lado do quadro, o que nunca muda e a trava de cor. Vira um bloco em inglês que entra igual em todo prompt.
- **Prompt do rosto base,** com a lista do que tirar (filtro, HDR, bokeh, luz de estúdio) e a regra para escolher a referência oficial.
- **Sheet de referência de 3 painéis** em cinza #808080: close 3/4 grande, corpo de frente, corpo de costas. Não 24 painéis, que fazem o rosto variar.
- **Still de cena em 4 blocos** (identidade, cena, realismo, fecho), com estética de celular, luz com fonte em cena e espaço livre no topo para o texto.
- **Frame final** para o método início+fim: olhos abertos, marcas nítidas, objetos no mesmo lugar.
- **Prompt do take de vídeo,** sem fala ou falado: fala no primeiro quadro, sem som de fundo, sem música, com a regra de cortar antes do defeito e o acabamento de voz.
- **Série com troca de roupa:** o mesmo rosto em vários looks, uma mudança por vez.
- **QC em 6 keyframes:** olhos, marcas, dedos, objetos, boca e enquadramento, com veredito APROVADO, APROVADO COM CORTE ou REFAZER.
- **Dois exemplos completos** (personal trainer e finanças pessoais) para você ver o resultado antes de começar.
- **O mind-clone inteiro** (5 camadas de DNA), para quem usa o Nirvana-OS e quer o clone na biblioteca.

### Antes e depois

| Problema | Sem método | Com o Avatar Director |
|---|---|---|
| Rosto muda entre imagens | descrever o rosto em texto a cada prompt | uma referência anexada + bloco de identidade fixo |
| Pele de plástico | empilhar "ultra realistic, 8K" | tirar filtro, HDR, bokeh e luz de estúdio; pedir poros e ruído de celular |
| Pinta ou brinco troca de lado | "pinta na bochecha esquerda" | traço descrito pelo lado do quadro |
| Objeto muda no vídeo | o avatar pega, bebe, pousa | objeto parado na mão, declarado como fixo no prompt |
| Celular aparece no quadro | "filmado pelo celular" | abertura "in a silent candid moment" |
| Defeito descoberto depois de postar | olhar o vídeo uma vez | 6 keyframes conferidos, corte antes do defeito |

### Prova: o que você confere antes de confiar

- **Método de produção real.** O DNA foi compilado de uma série de vídeos com o mesmo avatar: cada trava do método (um anexo de rosto por still, sheet de 3 painéis, objeto parado, corte antes do bug) nasceu de um defeito visto em take. Está tudo aberto em `data/mind-clone/`.
- **Validado.** `squads validate` dá **SAFE** no squad, e o validador do Nirvana-OS admite o squad sem erros.
- **Aberto e só texto.** Nada para executar no seu computador além do que você mandar. Leia cada arquivo antes de usar. Licença MIT.
- **Exemplos no pacote.** Os dois exemplos em `examples/` mostram a ficha e os prompts prontos para colar.

### Instalar

Você precisa do Node.js (para o `npx`) e de um agente de IA que leia squads: Claude Code, Codex ou Gemini CLI. Quem é do Genesis Circle e tem o Nirvana-OS segue a opção B.

**Opção A: Claude Code, sem Nirvana (2 passos)**

1. Baixe o squad. Ele vai para a pasta `squads/avatar-director` dentro da pasta onde você rodar o comando.

```bash
cd ~
npx squads add avantis-agency/avatar-director/avatar-director -y
```

O mesmo comando já cria um comando do agente no Claude Code (pasta `.claude/commands/ava/`): no chat, digite `/` e procure `ultrarealistic-avatar-director`.

2. Instale também como subagente do Claude Code (opcional, para chamar pelo nome em qualquer projeto).

```bash
mkdir -p ~/.claude/agents
cp ~/squads/avatar-director/agents/ultrarealistic-avatar-director.md ~/.claude/agents/
```

No Windows (PowerShell): `New-Item -ItemType Directory -Force $HOME\.claude\agents; Copy-Item $HOME\squads\avatar-director\agents\ultrarealistic-avatar-director.md $HOME\.claude\agents\`

**Opção B: com o Nirvana-OS (3 passos)**

```bash
cd ~
npx squads add avantis-agency/avatar-director/avatar-director -y
nrv validate squad avatar-director --fix
nrv activate avatar-director
```

Quer também o mind-clone na sua biblioteca? Copie `~/squads/avatar-director/data/mind-clone/ultrarealistic-avatar-director` para `~/businesses/_library/dna/` e rode `nrv validate mind-clone ultrarealistic-avatar-director --fix`.

| Se aparecer | Faça |
|---|---|
| `npx` não é reconhecido | Instale o Node.js LTS (`winget install OpenJS.NodeJS.LTS` no Windows, `brew install node` no macOS), feche e abra o terminal. |
| `No squad.yaml found` | Confira o comando: o caminho termina em `/avatar-director/avatar-director`. |
| O agente não aparece no Claude Code | Feche e abra o Claude Code depois de copiar o arquivo para `~/.claude/agents/`. |

**Baixou pelo botão ".zip" do squads.sh?** Descompacte a pasta `avatar-director` dentro de `~/squads/` e siga do passo 2 da sua opção. Este pacote é só texto, então o zip traz tudo.

### Primeiro avatar em 3 passos

1. **Peça no chat:** "use o ultrarealistic-avatar-director: quero um avatar para o nicho de &lt;seu nicho&gt;, falando com &lt;seu público&gt;, tom &lt;seu tom&gt;". No Nirvana, o comando é `*criar-avatar`.
2. **Confira a ficha.** Ele marca o que decidiu por você e pergunta só o que muda o rosto. Gere o rosto base no seu gerador e escolha a referência pela regra que ele dá.
3. **Peça a cena e o take** (`*frame`, `*frame-final`, `*take`), gere no seu gerador de vídeo e mande os quadros para o `*qc` antes de postar.

### Comandos

| Comando | O que faz |
|---|---|
| `*criar-avatar` | Briefing → ficha → rosto base → sheet → QC |
| `*ficha` | Ficha de identidade |
| `*rosto-base` | Prompt do rosto base |
| `*sheet` | Sheet de 3 painéis |
| `*frame` | Still de cena em 4 blocos |
| `*frame-final` | Frame final para início+fim |
| `*take` | Prompt de vídeo, sem fala ou falado |
| `*qc` | QC em 6 keyframes |
| `*serie` | Série com troca de roupa |

### O que tem dentro

**Agente**

| Agente | Papel | Archetype |
|---|---|---|
| `ultrarealistic-avatar-director` | Dirige o avatar do briefing ao take aprovado, com o DNA completo do clone | Builder |

**Tasks**

| Task | O que entrega | atomic_layer |
|---|---|---|
| `fillIdentityCard()` | ficha de identidade + identity lock | Molecule |
| `writeBaseFacePrompt()` | prompt do rosto base | Atom |
| `writeReferenceSheetPrompt()` | prompt do sheet de 3 painéis | Atom |
| `writeSceneStillPrompt()` | still em 4 blocos + location plate | Molecule |
| `writeClosingFramePrompt()` | frame final | Atom |
| `writeVideoTakePrompt()` | prompt do take + acabamento de voz | Molecule |
| `runAvatarVisualQc()` | QC em 6 keyframes | Molecule |
| `writeWardrobeSeriesPrompt()` | série com troca de roupa | Atom |

**Workflows**

| Workflow | Sequência |
|---|---|
| `create-avatar` | ficha → rosto base → sheet → QC |
| `produce-avatar-take` | still → frame final → take → QC |
| `avatar-series` | troca de roupa → QC |

```text
avatar-director/
├── squad.yaml
├── agents/ultrarealistic-avatar-director.md
├── tasks/            8 tasks
├── workflows/        3 workflows
├── templates/        identity-card.md, four-block-prompt.md
├── checklists/       six-keyframe-qc.md
├── examples/         avatar-personal-trainer.md, avatar-financas-pessoais.md
├── config/
└── data/mind-clone/ultrarealistic-avatar-director/
```

### Ferramentas

Funciona com qualquer gerador competente. Os prompts saem em inglês, prontos para colar. Exemplos: Nano Banana Pro para imagem; Veo 3.1 (modo Frames), Kling ou Meta Muse para vídeo. O ffmpeg é opcional, só para extrair os keyframes do QC e aplicar o acabamento de voz.

### Uso responsável

- O Avatar Director não cria o rosto de uma pessoa real sem consentimento documentado, nem nudez, conteúdo sexual, violento ou avatar infantil.
- Marque o conteúdo como gerado por IA na plataforma (TikTok, Instagram, Facebook e YouTube têm o rótulo) e confira a regra do país onde você publica.
- Ele não promete views, seguidores nem vendas.

### Licença e créditos

MIT. Mind-clone *Ultrarealistic Avatar Director* compilado pela Fábrica de Gênios do Nirvana-OS; squad publicado por avantis-agency. Combina com o **EditAi**, também grátis no squads.sh, para editar os takes: `npx squads add avantis-agency/editai/editai -y`.

### Baixe agora

É grátis, instala em 2 passos e o seu próximo avatar já sai com o rosto travado.

```bash
npx squads add avantis-agency/avatar-director/avatar-director -y
```
