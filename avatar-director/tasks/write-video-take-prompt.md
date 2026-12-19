---
name: write-video-take-prompt
description: "Write the image-to-video take prompt, silent (start+end frames, 8-10 s) or spoken (one line per clip, speech on the first frame, no background sound), with camera, sound and identity locks, the cut-before-the-bug rule and the voice finish for spoken takes."
task: writeVideoTakePrompt()
responsavel: "Ultrarealistic Avatar Director"
responsavel_type: Agente
atomic_layer: Molecule
Entrada:
  - campo: start_frame
    tipo: path
    origen: "usuário (still aprovado de writeSceneStillPrompt())"
    obrigatorio: true
  - campo: end_frame
    tipo: path
    origen: "usuário (frame final de writeClosingFramePrompt(); obrigatório no take sem fala)"
    obrigatorio: false
  - campo: spoken_line
    tipo: string
    origen: "usuário (a fala do clipe, já escrita; vazio = take sem fala)"
    obrigatorio: false
  - campo: location_plate
    tipo: path
    origen: "usuário (cenário vazio de writeSceneStillPrompt(), se existir)"
    obrigatorio: false
Saida:
  - campo: take_prompt
    tipo: file
    destino: "usuário (gerador de vídeo) e runAvatarVisualQc()"
    persistido: true
  - campo: voice_finish
    tipo: string
    destino: "usuário (pós do take falado, antes da edição)"
    persistido: true
Checklist:
  pre-conditions:
    - "existe um frame inicial aprovado"
    - "take sem fala: existe o frame final"
  post-conditions:
    - "o prompt proíbe som de fundo e música"
    - "o prompt diz que objetos não aparecem, somem nem mudam de forma"
    - "take falado: uma fala só, começando no primeiro quadro, volume cheio"
    - "o arquivo traz a regra de corte antes do bug e manda para o QC"
---

# writeVideoTakePrompt()

## Pipeline Diagram

```
┌──────────────┐   ┌───────────────┐   ┌──────────────┐     ┌──────────────────────────┐     ┌──────────────────────────┐
│ frame inicial│ + │ frame final   │ + │ fala (opc.)  │────▶│ writeVideoTakePrompt()   │────▶│ prompts-<avatar>-take.md │
└──────────────┘   └───────────────┘   └──────────────┘     └──────────────────────────┘     └────────────┬─────────────┘
                                                                                                          ▼
                                                                                              runAvatarVisualQc()
```

## Input

Frame inicial; frame final (take sem fala); a fala já escrita (take falado); location plate, se houver. O roteiro vem pronto: escrever a fala está fora do escopo.

## Steps

### Take sem fala (início + fim)

1. Modo do gerador: início + fim (ex.: Frames no Veo 3.1 ou no Flow, primeiro e último quadro no Kling). Duração 8-10 s (DNA L4.2).
2. Prompt:

```
In a silent candid moment. The person from the first frame, identical face, {{ação simples que liga o início ao fim}}.
Static phone camera resting at chest height, no camera movement, no zoom, deep focus.
{{Objeto}} stays in {{mão/lugar}} the whole time; it does not appear, disappear or change shape or color.
Eyes stay open at the end. Natural blinking only. Hands relaxed, five fingers on each hand.
No background sounds at all. No music. No other people. The phone that films is never visible.
Same light and colors as the first frame: neutral white balance, no HDR, no filter.
```

### Take falado (uma fala por clipe)

1. Use o frame inicial como referência (image-to-video). Uma fala por clipe.
2. Prompt:

```
The person in the image looks at the lens and says, in {{idioma}}, at full natural volume: "{{fala}}"
Starts speaking on the very first frame, with no breath before the opening syllable. Ends with the mouth closed.
Static phone camera, no camera movement. Natural small head movements and blinking only.
{{Objeto}} stays still; it does not appear, disappear or change shape or color.
No background sounds at all. No music. No other voices. The phone that films is never visible.
Identical face to the image; do not beautify.
```

3. **Pós do take falado** (antes da edição): inspecionar, transcrever e comparar com a fala; trocar a voz por speech-to-speech se a voz não for a do avatar; sincronizar; cortar; aplicar o acabamento de voz e conferir a respiração (DNA L5.1, passo 5).
4. **Acabamento de voz** (DNA L4.4), por exemplo com ffmpeg:

```bash
ffmpeg -i take.wav -f lavfi -t "$(ffprobe -v error -show_entries format=duration -of csv=p=0 take.wav)" -i "anoisesrc=color=brown:amplitude=0.02" \
  -filter_complex "[0:a]highshelf=f=4500:g=3,equalizer=f=250:t=q:w=1:g=-1.5[v];[1:a]highpass=f=80,lowpass=f=6000,volume=-58dB[n];[v][n]amix=inputs=2:normalize=0[out]" \
  -map "[out]" take-final.wav
```

   Nunca use as pausas do bruto como ambiente: nelas sobra voz do gerador.

### Os dois

5. Regra de corte: o take termina antes de qualquer pegada de objeto, mão deformada ou olho fechando (DNA L3.7).
6. Encaminhe o resultado para `runAvatarVisualQc()`.

## Output

`prompts-<avatar>-take-<cena>.md` com o prompt, os anexos, a regra de corte e, no falado, a pós e o acabamento de voz.

## Acceptance Criteria

- "No background sounds at all" e "No music" no prompt.
- Objeto declarado como fixo, sem aparecer, sumir ou mudar.
- Take falado: uma fala, começando no primeiro quadro, volume cheio.
- Regra de corte antes do bug e encaminhamento para o QC.
