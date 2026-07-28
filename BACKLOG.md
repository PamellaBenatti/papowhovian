# Backlog — Papo Whovian

Itens pendentes que precisam de configuração externa antes de implementar.

---

## Google Analytics

Adicionar rastreamento de visitas ao site.

**O que fazer:**
1. Criar propriedade em https://analytics.google.com
2. Copiar o ID no formato `G-XXXXXXXXXX`
3. Adicionar em `config/_default/hugo.toml`:
   ```toml
   [services]
     [services.googleAnalytics]
       ID = "G-XXXXXXXXXX"
   ```
   Hugo injeta o script automaticamente via `baseof.html`.
