Compacta as notas em um arquivo zip com a data de hoje.

Rode o comando:
```
zip -r "backups/dev-notes-$(date +%Y-%m-%d).zip" . -x "backups/*" -x ".claude/*" -x "*.zip"
```

Crie a pasta `backups/` se não existir. Informe o caminho do arquivo gerado.
