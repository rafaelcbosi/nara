# Sistema de edição de vídeo do Rafael (operado pelo Claude)

Versão 1 · 14/12/2026 · fonte: e-mail da Amora "Claude — sistema de edição de vídeo do Rafael (2026-12-14)", aprovado pelo Rafael.

## Objetivo
O Rafael grava em uma tomada e manda o bruto. O sistema devolve o vídeo editado para revisão, no estilo de cada perfil. Nada é publicado sem o "aprovado" do Rafael.

## Perguntas de entrada (uma mensagem só, com opções numeradas)
Só pergunto o que o Rafael não disser.

1. Plataforma: Reels, Shorts, TikTok ou YouTube longo
2. Duração:
   - curto: 15–30s
   - médio: 30–60s
   - longo: 60–90s
   - YouTube com capítulos
3. Perfil: @rafaelbosi ou @cobo.ag
4. Objetivo: descoberta, salvamento, comentário, clique ou venda
5. Template: 1 a 6, ou "escolhe você"
6. CTA:
   - @rafaelbosi: MUSE/SPRINT no direct
   - @cobo.ag: link da bio
7. Prazo

## Templates
1. **Falando para a câmera:** corte por frase, zoom alternado e sem legenda queimada (salvo pedido).
2. **Tela dividida Muse:** exemplo em cima, Rafael embaixo, ícones e textos curtos.
3. **Lista na tela:** itens numerados aparecendo um a um.
4. **UGC/grooming:** cortes de cerca de 1s, close do produto antes de aplicar e reveal no fim.
5. **Demo favoritos/afiliado:** problema nos 3s iniciais, demonstração, resultado e CTA de link.
6. **Bastidor/processo:** tela gravada com rosto, mostrando a IA trabalhando.

## Fluxo
1. Registrar o pedido.
2. Confirmar template, objetivo e CTA.
3. Receber o bruto e o brand kit. Transcrever e mapear erros e repetições: de cada repetição, fica só a última tomada boa.
4. **Prévia cena a cena** e **folha de frames:** um frame por cena, numerado, mais 3 opções de capa. Cada cena traz tempo, fala, corte, zoom, texto na tela, imagem de apoio e CTA.
5. Passe de **coerência**:
   - arco: gancho → contexto → prova → CTA
   - continuidade de olhar, fundo, luz, cor e volume
   - texto na tela batendo com a fala
   - nenhuma cena sem função
6. Passe de **retenção:** uma quebra de padrão a cada 3–5s e loop aberto quando couber, sem clickbait falso.
7. O Rafael aprova ou pede mudança citando a cena ou o tempo. Aplico só o pedido, e cada revisão gera uma versão nova (v2, v3…) sem apagar a anterior.
8. Renderizar e entregar para revisão. Publicação só com o "aprovado" do Rafael.

## Saída
- Formato: vertical 1080x1920, voz sempre acima da música, volume nivelado. Só música com uso permitido.
- Nome do arquivo: `AAAA-MM-DD_perfil_template_titulo-curto_v1.mp4`.
- Vai junto: legenda sugerida, texto de capa, hashtags e, no YouTube, título, descrição e comentário fixado.
- Checklist: gancho, cortes, zoom, legibilidade, grafia "Muse"/"Claude", assinatura única @cobo.ag (só nos vídeos da Cobo), CTA, privacidade, nome/versão.

## Regras que não mudam
- Nunca inventar resultado, número, ferramenta ou experiência. O Rafael edita em CapCut/Edits, nunca em Premiere/After Effects.
- Vídeo da empresa só em trial, sem nome, logo, uniforme ou ambiente identificável.
- O @rafaelbosi é natural; a Cobo entra como fração pequena.

## Comandos rápidos
- "Edita esse bruto no template 2 para a Cobo"
- "Prévia primeiro"
- "Muda a cena 3"
- "Aprovado, renderiza"
- "Mesmo vídeo, versão @rafaelbosi"

## Como o Claude opera (técnico)
- **Edição:** ffmpeg no ambiente do Claude (corte, zoom, split screen, texto, capa, nivelamento de áudio, render 1080x1920). Já está instalado.
- **Entrada do bruto:** o Rafael sobe o arquivo numa pasta do Google Drive, por exemplo "Brutos para o Claude", e manda o nome no pedido.
- **Entrega:** o vídeo final e a folha de frames vão para o Drive, com o link mandado por e-mail ou mostrado no chat.

## O que falta para o 1º vídeo de teste
1. Um bruto curto (30–60s) de um assunto já aprovado, de preferência para o template 1 ou 5.
2. Brand kit de cada perfil: 2 cores (hex), 1 fonte e o logo/assinatura @cobo.ag em PNG.
3. Pasta do Drive definida para os brutos.

## Riscos e ajustes antes de gravar
- **Transcrição automática:** o modelo de transcrição precisa ser baixado de um site que a rede do Claude bloqueia hoje.
  - Plano B: o Rafael manda a legenda automática do CapCut/Edits (.srt) junto.
  - Plano C: liberar o host do modelo na rede.
- **Tamanho do arquivo:** brutos acima de ~500 MB atrasam. Gravar em 1080p, não em 4K.
- **Música:** só faixas com licença. O ideal é adicionar a música em alta no próprio app na hora de publicar.
- **Legenda queimada:** o template 1 vem sem legenda, mas Reels sem legenda perdem quem assiste sem som. Sugestão: legenda curta só no gancho.
