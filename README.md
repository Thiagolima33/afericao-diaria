# Aferição Diária (Repo-Ready)
Pronto para publicar via GitHub → Vercel.

## Estrutura
- index.html, painel.html (estáticos)
- static/ (CSS, logo)
- api/ (funções Node serverless)
- vercel.json (version 2)
- package.json

## Deploy
1. Crie um repositório no GitHub e suba todos esses arquivos na raiz.
2. No Vercel → New Project → Import from GitHub → selecione o repo.
3. Framework: Other; Build/Output: em branco.
4. Em Settings → Environment Variables crie:
   - DB_HOST, DB_USER, DB_PASSWORD, DB_NAME, JWT_SECRET
5. Redeploy e abra a URL.

## Login de teste
Email: thiago@mc-engenharia.com
Senha: 123456
