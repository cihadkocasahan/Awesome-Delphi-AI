# Agent Kuralları

- Bu repoya yapılan tüm commit'ler **yalnızca** `Cihad Kocaşahan <cihadkocasahan@gmail.com>`
  kimliğiyle atılmalıdır.
- Agent'lar (Devin, Claude, Codex vb.) commit atmadan önce mutlaka:

  ```bash
  git -c user.name="Cihad Kocaşahan" -c user.email="cihadkocasahan@gmail.com" commit ...
  ```

  veya repo lokalinde `git config user.name` / `user.email` ayarlanmalıdır.
- `devin-ai-integration[bot]`, `noreply@github.com` veya başka herhangi bir
  bot/anonim kimlikle commit **kabul edilmez**; fark edilirse author
  yeniden yazılıp force-push yapılır.
- Keşif hattı otomasyonu (`automation/`) hermes cron job `bea9df280ce5`
  üzerinden çalışır; commit kimliği `catalog-credentials.json` içindeki
  `CATALOG_GIT_NAME` / `CATALOG_GIT_EMAIL` değerlerinden gelir — bu değerleri
  değiştirmeyin.
