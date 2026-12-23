---
name: motion-studio
description: Produzir, renderizar e revisar vídeos de motion graphics, animação, tipografia cinética, Reels/Shorts, lyric videos, visualizers, explicadores, lançamentos, gráficos animados, infográficos, b-roll, lower thirds e overlays; combinar direção de arte, timing, motores de animação e controle de qualidade.
---

# Motion Studio

Camada de orquestração do fork, preservando as dez skills originais da iArt (MIT). Produza o vídeo solicitado e o projeto editável quando possível, não apenas roteiro ou apresentação estática.

## Brief e direção
- Defina objetivo, audiência, duração, proporção, texto exato, material de origem, áudio e formato. Assuma defaults reversíveis: vertical 1080x1920, horizontal 1920x1080, quadrado 1080x1080, a 30 fps. Adapte aos requisitos reais da plataforma.
- Preserve autenticidade, letra, gravação e referências aprovadas. Não substitua música por áudio gerado sem autorização. Não invente fatos, resultados ou marcas. Não envie arquivos privados a terceiros nem assuma gastos sem autorização; respeite políticas corporativas.
- Leia motion-art-direction e animation-principles antes de montar storyboard com timecodes, visual, texto/locução e transição. Fixe paleta, tipografia, hierarquia, easing e ritmo. Faça keyframes estáticos antes de animar.

## Roteamento
Leia somente as skills abaixo conforme o assunto. Em um clone completo, estão em skills/<nome>/SKILL.md; em uma instalação individual, localize as skills irmãs instaladas ou consulte o repositório público: https://github.com/leodiasmartins-droid/motion-skills/tree/master/skills . Não presuma que as dependências ou credenciais estejam disponíveis.

| Objetivo | Skill |
|---|---|
| Direção visual | motion-art-direction |
| Movimento natural e ritmo | animation-principles |
| Explicação narrada | explainer-video |
| Lançamento de software | repo-launch-video |
| Dados e gráficos | chart-animation |
| Ícones e infográficos | animated-infographic |
| Complementar vídeo real | talking-head-b-roll |
| Composição React paramétrica | remotion-video |
| Animação Canvas determinística | javascript-animation |
| Overlay com transparência | lower-thirds |

Combine JavaScript/Remotion e a direção visual para tipografia cinética, Reels e lyric videos; use as batidas e a letra real, não uma sequência arbitrária de efeitos. Para dados, preserve unidades, período e valores no quadro final. Para fala, preservar voz original e sincronizar com timestamps de palavras. Utilize transcrição local quando possível; o script upstream pode escolher um API externo, portanto audite opções e obtenha autorização antes de qualquer upload privado.

## Produção
1. Escolha motor e valide dependências: Canvas local para 2D reproduzível; Remotion para sequências React e dados; FFmpeg para corte, composição e encoding. Se navegador não funcionar, usar Python/Pillow + FFmpeg como alternativa procedural 2D quando adequada. Para cenas orgânicas ou 3D, escolher ferramenta disponível e autorizada. Revise código e versões antes de instalar ou executar dependências de terceiros.
2. Gere preview de baixa resolução. Inspecione frames do começo/meio/fim, holds de cada cena, transições, textos, áreas seguras e sincronização. Ajuste a fonte; preservar versões aprovadas.
3. Renderize master com os mesmos props, em resolução final. MP4 H.264 / yuv420p e AAC se houver som; overlay WebM VP9 alpha ou ProRes 4444, com transparência real.
4. Rode tools/verify/probe-mp4.sh com resolução e fps esperados; verifique também duração, codec e áudio reais via ffprobe. Use tools/verify/contact-sheet.sh para revisão visual e ffmpeg -v error -xerror -i arquivo.mp4 -map 0:v:0 -map 0:a? -f null - para validar decodificação. Para overlays, confira o canal alpha sobre fundos claros e escuros. Revise trechos em movimento e escute o áudio quando presente. Corrija e reteste antes da entrega.
5. Entregue arquivo reproduzível, fonte editável quando possível, especificações verificadas e limitações concretas. Um preview ou um smoke test sintético não equivale à aprovação do vídeo final.

## Manutenção
Preserve autoria e licença do upstream iart-ai/motion-skills. A base original deste fork corresponde a eaa73411fc299ef205c89ada88f0d74f018378d1. Compare e audite mudanças do upstream e reteste antes de incorporar atualizações. Os 19 packs adicionais podem ser avaliados sob demanda; não instale todos indiscriminadamente.
