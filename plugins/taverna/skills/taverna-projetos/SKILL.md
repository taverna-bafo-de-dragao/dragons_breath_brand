---
name: taverna-projetos
description: Mapa dos projetos da Taverna Bafo de Dragão — o que cada um produz, onde fica e como entrega para os outros. Carregue quando o trabalho sair do projeto atual ou depender de outro projeto (publicar um jogo no Hub, pedir uma arte, divulgar uma música, usar um livro).
---

# Projetos da Taverna

Todos ficam em `C:\Projetos\` e no GitHub em `taverna-bafo-de-dragao/<nome>`.

| Projeto | Faz | Entrega para |
|---|---|---|
| `dragons_breath_lore` | Guarda a lore oficial | Todos (só leitura) |
| `dragons_breath_hub` | Site: wikis, sistemas, sessões, catálogo de jogos | Público |
| `dragons_breath_brand` | Este plugin: marca e regras comuns | Todos os projetos |
| `dragons_breath_library` | Livros das campanhas | Hub (página do livro), Studio (divulgação) |
| `dragons_breath_games` | Abriga os jogos; cada jogo tem repositório próprio (`dragons_breath_<jogo>`) | Hub (link para o jogo publicado) |
| `dragons_breath_artist` | Direção de arte e prompts de imagem | Hub, Games, Library, Studio, Bard |
| `dragons_breath_studio` | Conteúdo para TikTok, Instagram e YouTube (experimental) | Redes sociais, sempre publicado pelo autor |
| `dragons_breath_bard` | Músicas (Suno), catálogo e lançamentos (DistroKid) | Plataformas de streaming, Studio |

## Como os projetos se falam

- **Lore**: lida em `../dragons_breath_lore`; mudança só por proposta (skill `taverna-lore`).
- **Jogos → Hub**: o jogo é publicado no próprio repositório (GitHub Pages). O Hub só lista o jogo e manda o jogador para lá: registro em `dragons_breath_hub/src/games/index.js`, campo `src` com a URL do jogo.
- **Pedir arte**: escreva um pedido em `dragons_breath_artist/requests/`, seguindo o modelo de lá. Os prompts saem em `dragons_breath_artist/prompts/`.
- **Pedir divulgação**: escreva um pedido em `dragons_breath_studio/requests/`, seguindo o modelo de lá. Os roteiros saem em `dragons_breath_studio/posts/`.
- **Pedir música**: escreva um pedido em `dragons_breath_bard/requests/`, seguindo o modelo de lá. O catálogo de músicas fica em `dragons_breath_bard/catalog.md`.
- **Outro projeto precisa de algo**: não edite o outro repositório. Escreva o pedido no `README` ou na pasta de entrada dele, ou peça ao autor para abrir uma sessão lá.
- **Arquivos grandes** (áudio, vídeo, PSD): fora do git. O repositório guarda o catálogo e os prompts; os arquivos ficam no armazenamento que o projeto indicar.
- **Publicação pública** (post, lançamento, push para Pages): só o autor decide.
