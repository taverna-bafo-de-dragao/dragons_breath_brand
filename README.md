# Taverna Bafo de Dragão — Brand

Marketplace de plugins do Claude Code com o que todos os projetos `dragons_breath_*` compartilham.

## Plugin `taverna`

| Skill | Para quê |
|---|---|
| `taverna-marca` | Nome, grafia, idioma, paleta, fontes e logo |
| `taverna-lore` | Onde fica a lore, como ler e como propor mudanças |
| `taverna-projetos` | O que cada projeto faz e como entrega para os outros |
| `taverna-delegacao` | Regra de dividir cada tarefa entre pelo menos 2 subagentes |

`assets/` guarda o emblema e o favicon da Taverna.

## Instalar num projeto

Para instalar à mão:

```
/plugin install taverna --marketplace taverna-bafo-de-dragao/dragons_breath_brand
```

Para que o projeto peça a instalação sozinho, use o `.claude/settings.json` dele:

```json
{
  "extraKnownMarketplaces": {
    "dragons-breath": {
      "source": { "source": "github", "repo": "taverna-bafo-de-dragao/dragons_breath_brand" }
    }
  },
  "enabledPlugins": {
    "taverna@dragons-breath": true
  }
}
```

Na primeira sessão do projeto, o Claude Code pergunta se deve instalar o marketplace. Depois de mudar uma skill aqui, faça push e rode `/plugin marketplace update dragons-breath` nos projetos.

Para testar uma mudança antes do push: `claude --plugin-dir C:\Projetos\dragons_breath_brand\plugins\taverna`.
