# Plano de Implementação — App de Finanças Pessoais

**Spec:** [2026-06-22-financas-pessoais-design.md](./2026-06-22-financas-pessoais-design.md)
**Data:** 2026-06-22

---

## Milestone 1 — Setup do Projeto

**Objetivo:** Projeto Next.js 14 rodando localmente com todas as dependências instaladas.

### Passos

1. Criar projeto Next.js com TypeScript e Tailwind CSS:
   ```bash
   npx create-next-app@latest financas-pessoais \
     --typescript --tailwind --eslint --app \
     --src-dir --import-alias "@/*" --no-turbopack
   cd financas-pessoais
   ```

2. Instalar shadcn/ui e inicializar (tema dark, base slate):
   ```bash
   npx shadcn@latest init
   ```
   Responder: style `default`, base color `slate`, CSS variables `yes`.

3. Adicionar componentes shadcn que serão usados:
   ```bash
   npx shadcn@latest add button card dialog input label select badge \
     dropdown-menu separator alert
   ```

4. Instalar Recharts:
   ```bash
   npm install recharts
   ```

5. Instalar Lucide React (ícones, já incluído pelo shadcn — verificar):
   ```bash
   npm install lucide-react
   ```

6. Verificar que `npm run dev` sobe sem erros e a página padrão do Next.js aparece em `http://localhost:3000`.

7. Limpar conteúdo padrão de `src/app/page.tsx` e `src/app/globals.css` (manter apenas o Tailwind base).

**Critério de conclusão:** `npm run dev` roda, `npm run build` passa sem erros, página em branco no browser.

---

## Milestone 2 — Tipos, Mock Data e Utilitários

**Objetivo:** Fundação de dados que todos os outros componentes vão usar.

### Arquivos a criar

**`src/lib/types.ts`**
- `type Categoria` — union dos 9 valores fixos
- `type TipoTransacao = 'receita' | 'despesa'`
- `interface Transacao` — id, descricao, valor, data, tipo, categoria, usuario_id, criado_em
- `interface FiltrosTransacao` — mes, ano, categoria (opcional), tipo (opcional), busca (opcional)
- `interface ResumoMensal` — receitas, despesas, saldo
- `const CATEGORIAS: Categoria[]` — array com as 9 categorias para uso em selects
- `const CORES_CATEGORIA: Record<Categoria, string>` — cor hex para cada categoria (usado nos gráficos e badges)

**`src/lib/mock-data.ts`**
- Array interno com 20 transações distribuídas nos últimos 6 meses (mix de receitas e despesas, todas as categorias representadas)
- `getTransacoes(filtros: FiltrosTransacao): Transacao[]` — filtra por mês/ano, categoria, tipo e busca
- `criarTransacao(data: Omit<Transacao, 'id' | 'criado_em'>): Transacao` — adiciona ao array com id aleatório
- `atualizarTransacao(id: string, data: Partial<Transacao>): Transacao` — atualiza no array
- `deletarTransacao(id: string): void` — remove do array
- `getResumoMensal(mes: number, ano: number): ResumoMensal` — soma receitas e despesas do mês
- `getHistorico6Meses(): { mes: string, receitas: number, despesas: number }[]` — últimos 6 meses para o gráfico de barras
- `getDespesasPorCategoria(mes: number, ano: number): { categoria: Categoria, valor: number }[]` — para o gráfico de pizza

**`src/lib/utils.ts`** (complementar ao utils do shadcn)
- `formatarMoeda(valor: number): string` — formata como "R$ 1.234,56"
- `formatarData(data: string): string` — formata ISO para "22/06/2026"
- `exportarCSV(transacoes: Transacao[], nomeArquivo: string): void` — gera e baixa arquivo .csv
- `getMesAtual(): { mes: number, ano: number }` — retorna mês e ano corrente

**Critério de conclusão:** Todas as funções exportadas, TypeScript sem erros (`npm run build`).

---

## Milestone 3 — Layout e Navegação

**Objetivo:** Estrutura visual do app com sidebar (desktop) e bottom nav (mobile), sem conteúdo real ainda.

### Arquivos a criar/modificar

**`src/middleware.ts`**
- Mock simples: deixa todas as rotas passarem (sem auth real ainda)
- Redireciona `/` para `/dashboard` (simula usuário logado)
- Bloqueia `/dashboard` e `/transacoes` sem cookie mock → redireciona para `/login`
- Adiciona cookie mock `mock-session=true` na rota `/login` para simular login

**`src/app/layout.tsx`** (root layout)
- Configura fonte Inter via `next/font/google`
- Aplica classe `dark` no `<html>` para dark mode global
- Sem sidebar aqui — ela fica no layout do grupo dashboard

**`src/app/(auth)/login/page.tsx`**
- Placeholder: só o texto "Tela de login — Milestone 7" por enquanto
- Botão "Entrar (mock)" que seta o cookie `mock-session=true` e redireciona para `/dashboard`

**`src/app/(dashboard)/layout.tsx`**
- Importa `Sidebar` e `BottomNav`
- Layout: `flex` com sidebar à esquerda no desktop, conteúdo à direita
- No mobile: sem sidebar, com `BottomNav` fixo na base

**`src/components/layout/Sidebar.tsx`** (Client Component)
- Logo/título "Finanças" no topo
- Links: Dashboard (`/`), Transações (`/transacoes`)
- Ícones Lucide: `LayoutDashboard`, `ArrowLeftRight`
- Botão "Sair" no rodapé (por ora só limpa cookie mock)
- Largura fixa 240px, altura 100vh, fundo `#1a1a1a`
- Link ativo destacado com fundo e cor de acento

**`src/components/layout/BottomNav.tsx`** (Client Component)
- Barra fixa na base, fundo `#1a1a1a`
- Dois ícones centralizados: Dashboard e Transações
- Link ativo com cor de acento
- Visível apenas em mobile (`md:hidden`)

**`src/app/(dashboard)/page.tsx`**
- Placeholder: "Dashboard — Milestone 4"

**`src/app/(dashboard)/transacoes/page.tsx`**
- Placeholder: "Transações — Milestone 5"

**Critério de conclusão:** Navegação funciona entre as duas telas, sidebar aparece no desktop, bottom nav no mobile, mock login/logout funcionam.

---

## Milestone 4 — Dashboard

**Objetivo:** Painel completo com cards de resumo e dois gráficos, usando dados mock.

### Arquivos a criar

**`src/components/dashboard/SeletorPeriodo.tsx`** (Client Component)
- Dois selects: mês (Janeiro–Dezembro) e ano (ano atual e 2 anteriores)
- Props: `mes`, `ano`, `onChange(mes, ano)`
- Valor padrão: mês e ano atual

**`src/components/dashboard/CardsResumo.tsx`** (Client Component)
- Recebe `ResumoMensal` como prop
- 3 cards lado a lado (grid 3 colunas desktop, 1 coluna mobile):
  - Receita Total — ícone TrendingUp, valor em verde (`#22c55e`)
  - Despesa Total — ícone TrendingDown, valor em vermelho (`#f43f5e`)
  - Saldo — ícone Wallet, valor em branco (positivo) ou vermelho (negativo)
- Cada card: título, valor formatado como BRL, fundo `#262626`, bordas suaves

**`src/components/dashboard/GraficoPizza.tsx`** (Client Component)
- Recebe `{ categoria: Categoria, valor: number }[]` como prop
- `PieChart` do Recharts com `Pie`, `Tooltip`, `Legend`
- Cores por categoria vindas de `CORES_CATEGORIA`
- Tooltip mostra valor formatado + percentual
- Título "Despesas por Categoria"
- `'use client'` obrigatório (Recharts é client-side)

**`src/components/dashboard/GraficoBarras.tsx`** (Client Component)
- Recebe `{ mes: string, receitas: number, despesas: number }[]` como prop
- `BarChart` do Recharts com duas barras por mês (receitas verde, despesas vermelho)
- Eixo X com nome abreviado do mês, eixo Y formatado como BRL
- Título "Histórico 6 Meses"
- `'use client'` obrigatório

**`src/app/(dashboard)/page.tsx`** (substituir placeholder)
- Server Component: chama `getResumoMensal`, `getDespesasPorCategoria`, `getHistorico6Meses` com mês/ano atual
- Renderiza `SeletorPeriodo`, `CardsResumo`, `GraficoPizza`, `GraficoBarras`
- Quando `SeletorPeriodo` muda, atualiza os dados (via `useRouter` + searchParams ou state local)
- Layout: cards no topo, gráficos em grid 2 colunas (desktop) / 1 coluna (mobile)

**Critério de conclusão:** Dashboard renderiza com dados mock, gráficos aparecem, trocar mês/ano atualiza os valores.

---

## Milestone 5 — Transações: Lista, Filtros e Exportação

**Objetivo:** Página de transações com lista completa, filtros funcionais e exportação CSV.

### Arquivos a criar

**`src/components/transacoes/FiltrosTransacoes.tsx`** (Client Component)
- Props: `filtros: FiltrosTransacao`, `onChange(filtros)`
- Controles: seletor mês/ano, select de categoria (+ opção "Todas"), select de tipo (Todos/Receitas/Despesas)
- Campo de busca com ícone Search (filtra em tempo real, debounce 300ms)
- Botão "Exportar CSV" chama `exportarCSV` com as transações filtradas

**`src/components/transacoes/TabelaTransacoes.tsx`** (Client Component)
- Recebe `transacoes: Transacao[]` como prop
- Desktop: tabela com colunas Data, Descrição, Categoria (badge colorido), Tipo, Valor, Ações
- Mobile: lista de cards — cada transação é um card com descrição, categoria, data e valor
- Valor: verde com `+` para receitas, vermelho com `-` para despesas
- Colunas Ações: botões Edit e Trash (ícones Lucide)
- Estado vazio: mensagem "Nenhuma transação encontrada" com ícone

**`src/app/(dashboard)/transacoes/page.tsx`** (substituir placeholder)
- Client Component (precisa de estado para filtros e lista)
- Estado: `filtros` (mês/ano atual, sem categoria/tipo/busca) e `transacoes` (resultado do mock)
- Efeito: re-chama `getTransacoes(filtros)` quando filtros mudam
- Renderiza `FiltrosTransacoes` + `TabelaTransacoes`
- Botões Editar/Excluir passam handlers para `TabelaTransacoes` (implementados na Milestone 6)

**Critério de conclusão:** Lista aparece com dados mock, todos os filtros funcionam, busca filtra em tempo real, CSV é baixado com as transações visíveis.

---

## Milestone 6 — Transações: CRUD

**Objetivo:** Criar, editar e excluir transações via modal.

### Arquivos a criar

**`src/components/transacoes/FormTransacao.tsx`** (Client Component)
- Renderiza dentro de um `Dialog` do shadcn
- Props: `transacao?: Transacao` (se passada, modo edição; senão, modo criação), `onSalvar(data)`, `onFechar()`
- Campos com validação:
  - Descrição: `Input`, obrigatório, mínimo 3 caracteres
  - Valor: `Input` type number, obrigatório, maior que 0
  - Data: `Input` type date, obrigatório
  - Tipo: dois botões toggle (Receita / Despesa), obrigatório
  - Categoria: `Select` com as 9 opções, obrigatório
- Botões: "Cancelar" (fecha sem salvar) e "Salvar"
- Validação inline: erro abaixo de cada campo inválido ao tentar salvar

**`src/components/transacoes/ConfirmacaoExclusao.tsx`** (Client Component)
- `AlertDialog` do shadcn
- Props: `aberto`, `onConfirmar()`, `onCancelar()`
- Mensagem: "Tem certeza? Esta ação não pode ser desfeita."

**Atualizar `src/app/(dashboard)/transacoes/page.tsx`**
- Adicionar estado: `modalAberto`, `transacaoEditando`, `excluindoId`
- Handler `handleSalvar`: chama `criarTransacao` ou `atualizarTransacao`, atualiza lista
- Handler `handleExcluir`: chama `deletarTransacao`, atualiza lista
- Botão "Nova Transação" abre o modal sem transação pré-preenchida
- Botão Editar na tabela abre o modal com a transação
- Botão Excluir na tabela abre `ConfirmacaoExclusao`

**Critério de conclusão:** Criar, editar e excluir funcionam, lista atualiza imediatamente, formulário valida todos os campos.

---

## Milestone 7 — Tela de Login

**Objetivo:** Tela de login com visual completo (sem integração Supabase real ainda).

### Arquivos a modificar

**`src/app/(auth)/login/page.tsx`** (substituir placeholder)
- Layout centralizado, fundo escuro, card branco/escuro no centro
- Logo/título "Finanças" com ícone
- Formulário:
  - Label + `Input` type email, placeholder "seu@email.com"
  - Label + `Input` type password, placeholder "••••••••"
  - Botão "Entrar" (largura total)
  - Link "Criar conta" abaixo
- Estado de erro: `Alert` vermelho com mensagem inline
- Submit mock: valida campos não vazios → seta cookie `mock-session=true` → redireciona para `/`
- Credenciais mock aceitas: qualquer e-mail/senha não vazios (erro se campos vazios)

**Critério de conclusão:** Tela aparece com visual final, login mock funciona, erro aparece se campos vazios.

---

## Milestone 8 — Integração Supabase

**Objetivo:** Substituir mock por Supabase real. Auth funcionando, dados persistidos no banco.

### Pré-requisitos (fazer antes de codar)
1. Criar projeto no [supabase.com](https://supabase.com)
2. Rodar o SQL do schema (seção 5 do spec) no SQL Editor do Supabase
3. Anotar `NEXT_PUBLIC_SUPABASE_URL` e `NEXT_PUBLIC_SUPABASE_ANON_KEY`

### Passos

1. Instalar cliente Supabase:
   ```bash
   npm install @supabase/supabase-js @supabase/ssr
   ```

2. Criar `.env.local` com as variáveis do Supabase.

3. **`src/lib/supabase/client.ts`** — cliente browser (para Client Components)
4. **`src/lib/supabase/server.ts`** — cliente server (para Server Components e middleware)

5. **Substituir `src/middleware.ts`** — usar `@supabase/ssr` para verificar sessão real; redirecionar para `/login` se não autenticado.

6. **Substituir `src/lib/mock-data.ts`** por `src/lib/supabase-data.ts` — mesmas assinaturas de função, implementadas com queries Supabase. Atualizar todos os imports nos componentes.

7. **Substituir `src/app/(auth)/login/page.tsx`** — usar `supabase.auth.signInWithPassword()` e `supabase.auth.signUp()`. Tratar erros reais do Supabase.

8. **Atualizar Sidebar** — logout chama `supabase.auth.signOut()`.

9. **Adicionar `usuario_id`** ao criar transação: pegar do `supabase.auth.getUser()`.

10. Testar fluxo completo: cadastro → login → criar transação → ver no dashboard → logout.

**Critério de conclusão:** App funciona com dados reais, RLS ativo (usuário A não vê dados do usuário B), logout funciona.

---

## Milestone 9 — Deploy na Vercel

**Objetivo:** App publicado e acessível via URL pública.

### Passos

1. Criar repositório no GitHub e fazer push do projeto:
   ```bash
   git init
   git add .
   git commit -m "feat: app de finanças pessoais completo"
   git remote add origin <url-do-repositorio>
   git push -u origin main
   ```

2. Acessar [vercel.com](https://vercel.com), conectar conta GitHub, importar o repositório.

3. Na tela de configuração do projeto na Vercel, adicionar as variáveis de ambiente:
   - `NEXT_PUBLIC_SUPABASE_URL`
   - `NEXT_PUBLIC_SUPABASE_ANON_KEY`

4. Clicar "Deploy". A Vercel roda `npm run build` automaticamente.

5. Acessar a URL gerada e testar o fluxo completo em produção.

6. Configurar domínio customizado (opcional).

**Critério de conclusão:** App acessível via URL pública, login e transações funcionando em produção.

---

## Resumo das Dependências

```
next >= 14.0.0
react >= 18.0.0
typescript
tailwindcss
shadcn/ui (via CLI)
recharts
lucide-react
@supabase/supabase-js    ← apenas a partir da Milestone 8
@supabase/ssr            ← apenas a partir da Milestone 8
```

## Ordem de Implementação

```
M1 Setup → M2 Dados/Tipos → M3 Layout → M4 Dashboard
→ M5 Lista Transações → M6 CRUD → M7 Login → M8 Supabase → M9 Deploy
```

Cada milestone é um incremento funcionando. Não avançar para a próxima sem o critério de conclusão da atual estar satisfeito.
