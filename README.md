# icbcacador.com.br

Site público da Igreja Casa da Bênção Caçador.

O código fica no repositório do app ([icb-cacador/icb-cacador.github.io](https://github.com/icb-cacador/icb-cacador.github.io), pasta `site/`),
junto com o banco e os testes. Este repositório só publica: o workflow **Publicar o site** monta a pasta `site/` do app e publica aqui.

- Roda todo dia às 6h (horário de Caçador), a cada mudança neste repositório e quando alguém pede em *Actions › Publicar o site › Run workflow*.
- Os textos e contatos são editados no app (Cadastro e privacidade › Site público) e aparecem na hora, sem publicar de novo.
- Variáveis do repositório: `VITE_SUPABASE_URL` e `VITE_SUPABASE_ANON_KEY` (a chave pública do Supabase).
