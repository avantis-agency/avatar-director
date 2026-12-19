# Coding standards — avatar-director

Este squad entrega texto (fichas, prompts, relatórios de QC), não código. As regras abaixo valem para tudo o que os agentes e tasks escrevem.

## Idioma

- Conversa, fichas e relatórios: na língua de quem usa (PT-BR por padrão).
- Prompts de geração: **sempre em inglês**, em bloco de código, prontos para colar.

## Nomes de arquivo na pasta de saída

| Artefato | Nome |
|---|---|
| Ficha | `ficha-<avatar>.md` |
| Prompts | `prompts-<avatar>-<etapa>[-<cena>].md` (etapa: rosto, sheet, still, frame-final, take, serie) |
| QC | `qc-<take-ou-frame>.md` |
| Referências | `ref-v1`, `ref-v2`... (a anterior fica marcada "não usar" na ficha) |

`<avatar>` e `<cena>` em kebab-case, sem acento.

## Regras de prompt

- Identity lock da ficha copiado **sem mudar uma palavra** em todo prompt.
- Traço assimétrico sempre pelo lado do quadro.
- Cor em palavras; HEX só a pedido.
- Anexos declarados com papel (rosto, cena, ambiente). Um anexo de rosto por still.
- Lista negativa obrigatória: beauty filter, airbrushed skin, studio lighting, ring light, bokeh, HDR.
- Nada de link de afiliado, ID de conta, e-mail ou chave dentro de prompt.

## Regras de QC

- Veredito binário (APROVADO, APROVADO COM CORTE, REFAZER), nunca "quase".
- Uma correção por refação.
- Nunca aprovar imagem que não foi vista.
