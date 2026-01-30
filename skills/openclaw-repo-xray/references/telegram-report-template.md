Use this as the *only* Telegram output (one message). Fill placeholders.

```text
📊 Monitor Moltbot - <HH:MM UTC>

📈 ATIVIDADE (<window>):
• PRs: +<prsCreated> criados | -<prsClosed> fechados | ✅<prsMerged> merged
• Issues: +<issuesCreated> criadas | -<issuesClosed> fechadas

📉 TENDÊNCIA:
<1 linha. Ex: "Primeiro snapshot - baseline estabelecido" ou "Backlog estabilizando" etc>

PRs abertas: <prsOpen> | Issues abertas: <issuesOpen>

🔗 AÇÕES:
• <commentsPosted> comentários postados (<commentsTotal> total)

Links postados:
• #<issue> → PR #<pr> (<comment_url>)
• #<issue> → PR #<pr> (<comment_url>)

🌟 DESTAQUE:
<2-4 linhas curtas, focadas em: volume, merges, gargalo de review, e 1-3 exemplos de PRs/issues relevantes>
```

If there were no new valuable connections, still send the same format but:
- commentsPosted = 0
- Links postados = "(nenhum)"
- Destaque explica rapidamente por que (ex.: "muitas conexões já auto-linkadas pelo GitHub")
