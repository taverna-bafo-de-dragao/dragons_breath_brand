# dragons_breath_brand

Marketplace do Claude Code com o plugin `taverna`, que todos os projetos `dragons_breath_*` instalam. Veja o [README](README.md).

## Regras deste projeto

- Toda tarefa com mais de um passo usa **pelo menos 2 subagentes** (skill `taverna-delegacao`).
- Uma skill daqui vale para **todos** os projetos. Só entra o que é comum a eles; o que é de um projeto só fica no `.claude/` dele.
- Fatos da marca (cores, fontes, grafia) vêm do que já existe no Hub e na lore. Não invente: o que não está decidido fica marcado como "em aberto".
- Depois de mudar o plugin, suba a versão em `plugins/taverna/.claude-plugin/plugin.json` e rode `claude plugin validate .`.
