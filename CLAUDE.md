# daily-Notes

Repositório de notas de desenvolvimento e documentação técnica.

## Convenções

- Arquivos em Markdown (.md)
- Organizar por tema/projeto em subdiretórios
- Manter notas concisas e objetivas
- **Não inventar informações**: pode corrigir gramática e melhorar redação, mas nunca adicionar dados que o usuário não forneceu

## Notas Diárias

**IMPORTANTE**: Sempre verificar a data atual do sistema (env) antes de criar ou consultar notas. "Hoje" = data em `Today's date` do env, "ontem" = dia anterior. **NÃO assumir que as notas são sequenciais** - pode ter finais de semana, feriados ou dias sem nota. Sempre olhar o relógio (env), nunca inferir a data pela última nota.

Quando o usuário pedir para registrar notas:
- Salvar em `daily/YYYY-MM-DD.md` (ex: `daily/2026-08-11.md`)
- Se já existir arquivo do dia, adicionar ao final
- Se for um novo dia, criar novo arquivo
- **Sempre mostrar a nota completa após qualquer edição**

### Estrutura do arquivo diário

```markdown
# YYYY-MM-DD

## Atividade do dia

Foco principal do dia (pode ser lista).

- Uma vez registrada, a atividade não é removida
- Se não concluída: mudou de prioridade ou transbordou para o próximo dia
- Fluxo de início de dia:
  1. Usuário pergunta "Quais as atividades de ontem?"
  2. Claude mostra as atividades do dia anterior
  3. Usuário informa o que concluiu e o que transborda para hoje

## Notas

Anotações gerais do dia.

## Alinhamentos

Tomadas de decisão e alterações de prioridade.

## Radar

- [ ] Item pendente para o futuro
- [x] Item finalizado

## Pessoas envolvidas

## Tags
```

### Radar

- Itens em formato checklist: `- [ ]` pendente, `- [x]` finalizado
- **Não transbordar radar**: ao criar nota de novo dia, não copiar itens pendentes do dia anterior (consultar `radar.md` quando necessário)
- **Finalizar item**: marcar como `- [x]`
- **Ao mostrar radar**: exibir apenas itens pendentes (`[ ]`) por padrão. Mostrar completo (incluindo finalizados) apenas se explicitamente pedido.

Arquivo centralizado: `radar.md`
- Réplica centralizada dos itens de radar de todas as notas diárias
- Ao adicionar item no radar da nota diária, adicionar também em `radar.md` com a data de origem
- Ao finalizar item, marcar como `[x]` em ambos os arquivos

## Tags

Arquivo de tags: `tags.md` (índice inverso)

Estrutura do tags.md:
```markdown
## nome-da-tag
- 2026-08-10
- 2026-08-11
```

Quando o usuário pedir para taguear uma nota:
1. Verificar se a tag já existe em `tags.md`
2. Buscar tags similares (singular/plural, typos, variações)
3. Se encontrar similar, perguntar se quer usar a existente ou criar nova
4. Se for nova, criar seção em `tags.md`
5. Adicionar a data da nota na seção da tag
6. Aplicar a tag na nota diária no formato `#tag`

Busca por tag: consultar `tags.md` para listar todas as notas com determinada tag.

## Jira

Arquivo de cards: `jira.md`

Quando o usuário enviar um link do Jira:
- Extrair o código do card (ex: `TS-8954` de `https://unicoidtech.atlassian.net/browse/TS-8954`)
- Adicionar em `jira.md` no formato: `- [TS-8954](https://unicoidtech.atlassian.net/browse/TS-8954)`
- Nas notas diárias, referenciar apenas pelo código: `TS-8954`

## Pessoas

Arquivo: `pessoas.md` (índice inverso)

Estrutura do pessoas.md:
```markdown
## Nome (Apelido)
Cargo/função
- 2026-08-10
- 2026-08-11
```

Quando o usuário mencionar uma pessoa:
1. Verificar se já existe em `pessoas.md`
2. Buscar nomes similares (typos, variações, apelidos)
3. Se encontrar similar, perguntar se quer usar o existente ou criar novo
4. Se for nova, criar seção em `pessoas.md` com cargo/função
5. Adicionar a data da nota na seção da pessoa

Busca por pessoa: consultar `pessoas.md` para listar todas as notas onde a pessoa aparece.

## Daily Report

Quando o usuário pedir "daily", "daily report" ou algo para falar na daily:
1. Ler a nota do dia anterior (o que foi feito/finalizado)
2. Ler a nota de hoje (o que vai fazer)
3. Montar resumo conciso para a daily:
   - **Ontem**: o que finalizou
   - **Hoje**: o que vai fazer
   - **Bloqueios**: se houver algum
