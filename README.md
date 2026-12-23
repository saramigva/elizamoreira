# Eliza Moreira Tattoo

Website, booking flow and client portal for an independent tattoo artist in Lisbon.

![Home page](docs/home.png)

- **Clients** sign in with an email link, fill in the consent and health form, choose a free slot and see their sessions, loyalty stamps and referral code.
- **The artist** manages her calendar, availability, support tickets and clients from an admin panel.
- **Privacy:** health answers are protected with Postgres row-level security, so clients can only read their own data.
- **Stack:** Next.js (App Router), TypeScript, Supabase, Vercel.

To see the interface with invented data and no login, run it locally and open `/demo/portal` or `/demo/painel`.

---

## Documentação (PT)

Site da Eliza Moreira, tatuadora independente em Lisboa. Next.js (App Router) + TypeScript, CSS simples com tokens de design.

## Correr localmente

```bash
npm install
npm run dev
```

## Páginas

| Rota | O que é |
| --- | --- |
| `/` | Site público |
| `/entrar` | Login sem palavra-passe (link por e-mail) |
| `/anamnese` | Ficha de anamnese (exige login; guarda na base de dados) |
| `/portal` | Portal do cliente: última sessão, selos, QR de referência, mapa corporal, chat pós-tattoo |
| `/painel` | Painel da Eliza (só `role = admin`): agenda, tickets, clientes, sessões, fichas, feedback |
| `/demo/portal`, `/demo/painel` | Os mesmos ecrãs com dados fictícios, para rever o design |
| `/privacidade` | Política de privacidade (rascunho, a rever) |

## Onde mexer

- `src/config/site.ts`: textos base, Instagram, WhatsApp e todas as decisões «a confirmar».
- `src/app/globals.css`: tokens de cor e tipografia (topo do ficheiro) e componentes.
- `src/components/SunSymbol.tsx` e `src/app/icon.svg`: símbolo da marca.
- `supabase/migrations/`: esquema da base de dados e regras de acesso (RLS).

## Backend (Supabase)

Projeto `elizamoreira` (eu-west-3). Variáveis em `.env.example`; copiar para `.env.local`.

- Cada cliente só lê os próprios dados; a Eliza lê tudo. Fotos e referências ficam em buckets privados.
- Horários livres: a Eliza define no painel o horário semanal, os dias fechados e a duração das sessões. A cliente escolhe um horário livre na ficha de anamnese (portal → «marcar sessão») e a Eliza confirma-o na ficha, o que cria a marcação na agenda.
- Registar uma sessão no painel dá um selo ao cliente e abre um ticket de cuidados pós-tattoo.
- Tornar a conta da Eliza administradora (depois de ela entrar uma vez):
  `update public.profiles set role = 'admin' where id = (select id from auth.users where email = '...');`
- Em Supabase → Authentication → URL Configuration, o Site URL e os Redirect URLs têm de apontar para o domínio do site (`https://.../auth/callback`).

## Por fazer

Pagamento do sinal (Stripe), agente automático no chat (precisa das regras de cuidados da Eliza), formulário de feedback para clientes, SMTP próprio para os e-mails de login.
