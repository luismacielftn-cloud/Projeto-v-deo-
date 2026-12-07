# Vídeo "3 coisas que não te deixam emagrecer" (só cortes + legenda simples)

Edição de 2026-12-07. Pedido: **legenda branca (não amarela), tirar os silêncios e fazer os cortes, só isso.**
Gravação no carro: 1440×2560 HEVC, 24 fps, 40,0 s, camisa preta, rosto no meio do quadro.
O vídeo não fica no git: se precisar refazer, peça o link do Drive ao usuário.

| Arquivo | O que é |
| --- | --- |
| `edl.json` | 16 trechos do `pausas.py` (início recuado para 0,4167 s), 40,0 s → 35,9 s. Aponta para `videos/v10/fonte.mp4`. |
| `transcript.json` | Palavras no tempo do cortado (`legenda.py mapear`), texto conferido. |
| `project.md` | Diário. |

## Refazer

```bash
python3 ferramentas/pausas.py videos/v10/fonte.mp4      # depois ponha 0.4167 no início do 1º trecho
python3 .claude/skills/video-use/helpers/render.py videos/v10/edit/edl.json -o videos/v10/edit/cortado.mp4
python3 ferramentas/legenda.py videos/v10/edit/cortado.mp4 retomar/tres-coisas-emagrecer/transcript.json \
  -o videos/v10/edit/final.mp4 --y 1540 --simples --entrega videos/v10/edit/entrega/tres-coisas-emagrecer.mp4
```
