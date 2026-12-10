---
name: taverna-lore
description: Como achar, ler e propor mudanças na lore oficial da Taverna Bafo de Dragão (projeto dragons_breath_lore). Carregue antes de escrever, desenhar, compor ou programar qualquer coisa que cite personagens, lugares, facções, eventos ou regras dos mundos e sistemas da Taverna.
---

# Lore da Taverna

A lore oficial mora em `dragons_breath_lore`, ao lado do projeto atual: `C:\Projetos\dragons_breath_lore` (ou `../dragons_breath_lore`).

| Pasta | Conteúdo |
|---|---|
| `worlds/<mundo>/` | Bíblia do cenário, história e wiki do Mestre (ex.: `worlds/eteria/`) |
| `campaigns/<id>.json` | Campanhas publicadas no Hub: páginas de história, personagens, itens, organizações, religiões, lugares |
| `systems/<sistema>/` | Material de origem dos sistemas: `vanguard`, `desolation`, `hypotheticals` |
| `proposals/` | Propostas ainda não aceitas. **Não são lore** |

## Regras

1. **Só leitura.** Nenhum projeto além do Hub grava na lore, e o Hub só grava em `campaigns/`.
2. **Antes de usar um fato, ache-o na lore.** Cite o arquivo de onde ele veio no seu relatório. Se não achar, o fato não existe: não preencha a lacuna por conta própria.
3. **Fato novo vira proposta.** Se o trabalho precisa de algo que a lore não tem (um personagem novo num livro, uma facção num jogo), escreva uma proposta em `../dragons_breath_lore/proposals/` seguindo `proposals/README.md` de lá e siga com o trabalho marcando o trecho como dependente dela. Escrever a proposta é a única gravação permitida na lore.
4. **Contradição é bloqueio.** Se o pedido contradiz a lore, pare e mostre os dois lados ao autor antes de continuar.

## Como buscar

- Nomes e termos: `Grep` em `worlds/` e `campaigns/` (os JSON das campanhas têm o texto das páginas).
- Para perguntas largas ("tudo sobre a Guerra do Éter"), mande um subagente explorar e devolver os trechos com caminho do arquivo.
- Os JSON de campanha são grandes (centenas de KB). Leia por busca, não inteiros.
