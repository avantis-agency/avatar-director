# Tech stack — avatar-director

## Runtime

- **Obrigatório:** um agente de IA que leia squads (Claude Code; também Codex e Gemini CLI). Sem chave de API, sem pacote, sem download.
- **Opcional:** Nirvana-OS (`nrv`), para ativar o squad e usar o mind-clone na biblioteca.
- **Opcional:** `ffmpeg`/`ffprobe`, para extrair os 6 keyframes do QC e aplicar o acabamento de voz. Sem ele, o QC é feito pausando o player.

## Geradores (exemplos, nunca exigência)

| Etapa | Exemplos | Recurso usado |
|---|---|---|
| Rosto, sheet, still, frame final, série | Nano Banana Pro (Google Flow / Gemini), ou outro gerador com imagem de referência | referência de imagem, modo edição |
| Take sem fala | Veo 3.1 (Frames), Kling, Meta Muse | primeiro e último quadro |
| Take falado | gerador de vídeo com fala a partir de imagem | image-to-video com áudio |
| Voz (opcional) | ferramenta de speech-to-speech | trocar a voz mantendo o tempo |

O método (DNA L1.3) não depende de nenhuma delas.
