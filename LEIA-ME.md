# Agudo em Números — arquivos do portal

## Estrutura
- `index.html` — portal principal (12 capítulos, hero, gráficos, contadores)
- `cadeia-produtiva.html` — painel Empresas por bairro (filtros + KPIs)
- `admin.html` — painel de edição (login por e-mail + abas Indicadores / Gráficos / Planilha)
- `vercel.json` — configuração de deploy (cleanUrls)
- `img/` — imagens

## Imagens — copie para a pasta `img/` com estes nomes exatos
O portal já procura por estes arquivos (e usa placeholders SVG se não existirem):

| Arquivo em `img/`      | Use a sua foto                                   |
|------------------------|--------------------------------------------------|
| `cidade-aerea.png`     | Captura da **vista aérea da cidade** (hero)      |
| `morro-agudo.png`      | Foto do **Morro Agudo** (capítulo Identidade)    |
| `cascata.png`          | Foto da **cascata** (capítulo Turismo)           |
| `logo-agudo.png`       | Logo oficial "Agudo — Meu Torrão Mais Amigo"     |
| `brasao.svg`           | (placeholder já incluído; troque pelo brasão real)|

As 4 capturas e o logo que você salvou na pasta do projeto servem diretamente —
basta renomear conforme a tabela e colocar em `img/`.

## Backend (já no ar)
- Projeto Supabase: `agudo-em-numeros` (`kqblnfkynhfvaztnpujw`, região São Paulo)
- Admin autorizado: `ronie.gabbi74@gmail.com`
- Login do painel: abra `admin.html`, informe o e-mail, clique no link recebido.

## Pendências (próximos passos)
1. Substituir a base **provisória** de 1.450 empresas pelo extrato real (Receita Federal) via aba Planilha do `admin.html`.
2. Conectores automáticos IBGE (população) + Comex (exportações) — Edge Functions + pg_cron.
3. Documentos PDF: proposta comercial + guia de operação.
4. Publicação: repositório GitHub `agudo-em-numeros` + projeto Vercel.
