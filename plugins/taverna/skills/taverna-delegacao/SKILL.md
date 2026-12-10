---
name: taverna-delegacao
description: Regra de trabalho dos projetos da Taverna Bafo de Dragão — dividir cada tarefa entre pelo menos 2 subagentes (modo ultracode). Carregue no início de qualquer tarefa com mais de um passo.
---

# Delegação para subagentes

Os projetos da Taverna rodam com **ultracode** ligado (`"ultracode": true` no `.claude/settings.json`). A regra da casa: **toda tarefa com mais de um passo usa pelo menos 2 subagentes.** A sessão principal planeja, distribui, confere e junta; os subagentes fazem.

## Como dividir

Divida por partes que não dependem uma da outra:

| Tarefa | Divisão típica |
|---|---|
| Escrever | um escreve, outro confere a lore e a continuidade |
| Programar | um implementa, outro testa ou revisa |
| Pesquisar | um subagente por fonte ou pasta |
| Criar variações (prompts, letras, cartas) | um subagente por variação ou lote |

Quando a tarefa não se divide de verdade, use o segundo subagente para **verificar** o trabalho do primeiro. Ele nunca fica de enfeite.

## Como passar a tarefa

Cada subagente começa do zero. A instrução precisa dizer:

1. O que fazer e como fica "pronto".
2. Os arquivos que ele deve ler, com caminho completo, incluindo os da lore que se aplicam.
3. Onde gravar o resultado, ou se não deve gravar nada.
4. O que devolver: o resultado e as decisões que tomou, curto.

## Quando não delegar

Uma pergunta, uma leitura ou uma edição pequena ficam na sessão principal. Abrir subagente para isso só gasta tempo e custo.

## Conferir antes de entregar

O relatório de um subagente não é prova. Leia o arquivo ou o diff antes de dizer ao autor que está pronto.
