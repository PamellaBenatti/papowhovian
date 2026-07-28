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

---

## Formspree (formulário de contato)

Ativar o envio de mensagens na página de Contato.

**O que fazer:**
1. Criar conta em https://formspree.io e cadastrar o formulário
2. Copiar o ID do formulário (ex: `xpznkwqr`)
3. Substituir em `layouts/pages/contato.html`:
   ```html
   action="https://formspree.io/f/SEU_ID_AQUI"
   ```
   →
   ```html
   action="https://formspree.io/f/xpznkwqr"
   ```
