# daily-Notes

Claude para gerenciamento de notas de desenvolvimento.

Sistema de notas diárias com suporte a:
- Atividades do dia e transbordo entre dias
- Radar de tarefas pendentes
- Tags e índice inverso
- Referências a cards do Jira
- Registro de pessoas envolvidas
- Daily report automático

## Dados confidenciais

Os arquivos de notas contêm dados pessoais e não são versionados. O `.gitignore` está configurado para ignorar:

- `daily/` - notas diárias
- `backups/` - backups em zip
- `radar.md` - tarefas pendentes
- `tags.md` - índice de tags
- `pessoas.md` - índice de pessoas
- `jira.md` - cards do Jira

**Se criar novos arquivos com dados pessoais, adicione-os ao `.gitignore`.**

**Se quiser versionar algo que está ignorado, remova do `.gitignore`.**
