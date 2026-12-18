# Nutrindo Juntos — site

Site institucional e de vendas da Nutrindo Juntos (educação em nutrição): cursos, eventos, assinatura,
galeria e captura de leads. Monorepo pnpm com um app só: `apps/web` (Next.js 16, App Router, Tailwind).

**Antes de qualquer trabalho, leia `docs/CONTEXTO-PROJETO.md`** (arquivo local, fora do Git porque o
repositório é público): cursos, preços, links da Hotmart,
o que está oculto, decisões da home, galeria, infraestrutura e pendências. Ao fechar uma mudança de
produto ou de deploy, atualize esse arquivo.

## Onde está cada coisa
- Dados de cursos e eventos: `apps/web/lib/mock-data.ts`. A camada `lib/database.ts` aceitaria Supabase,
  mas ele não está configurado em produção (verificado em 18/12/2026). Payload CMS e Vercel foram o plano
  original e não existem no projeto.
- Cores, fontes e tema: `apps/web/tailwind.config.ts` e `app/globals.css`. Não invente cor fora deles.
- Formulários e leads: `apps/web/app/api/*` (contato, leads, newsletter), com Brevo, validação Zod no
  servidor, consentimento obrigatório (`consent: true`) e limite de envio (`lib/rate-limit*.ts`).
- Galeria: fluxo em `docs/CONTEXTO-PROJETO.md`; nunca publicar com `MODO_DEMONSTRACAO = true`.

## Comandos (na raiz)
- Dev: `PORT=3001 pnpm --filter web dev`
- Checagens: `pnpm lint`, `pnpm type-check`, `pnpm test` (Vitest), `pnpm test:e2e` (Playwright)
- Build: `pnpm build`. **Nunca com o dev no ar**: os dois escrevem em `.next` e o corrompem. Pare o dev,
  apague `.next` e rebuilde.

## Publicar
Commit e push na `main` (Git por HTTPS com a credencial do `gh`), depois `ssh vps "vps-deploy nutrindojuntos"`:
faz backup, testa e volta sozinho se falhar. O servidor é o mesmo do alias antigo `hostinger-nj`.

## Regras
- Preço com juros embutido: nunca escrever "sem juros" em NCA nem na Trilha Empreendedora.
- O nome antigo "Nutri CEO" não volta ao site (direitos autorais); o endereço antigo só redireciona.
- Fotos de alunas e parceiros só com uso autorizado; originais ficam fora do Git (`_fotos-entrada/`,
  `_logos-parceiros/`).
- Documentação de biblioteca (Next.js, Zod, Brevo, shadcn): consulte o Context7 antes de escrever código
  que dependa da API.
- O repositório é público: segredos, preços internos e dados de clientes nunca entram nele. Antes de
  mexer em servidor ou dependências, leia `RESUMO_SEGURANCA_2026-04-19.md`.
