# Agropecuária RN

Site com catálogo de produtos e pedidos pelo WhatsApp.

- `index.html` — site público (lê os produtos do Supabase)
- `admin.html` — área da loja: login, preços, ofertas, fotos, esgotado
- `js/config.js` — URL e chave publicável do Supabase, categorias

Banco: Supabase (tabelas `lojas`, `loja_admins`, `produtos`; bucket `produtos`), com RLS.
