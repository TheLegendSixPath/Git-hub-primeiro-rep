# Design Spec — App de Finanças Pessoais

**Data:** 2026-06-22
**Status:** Aprovado

---

## 1. Problema

Pessoas físicas têm dificuldade em controlar finanças pessoais de forma simples e visual. Informações ficam dispersas entre extratos, planilhas e anotações. Não há visão consolidada de receitas, despesas e saldo.

## 2. Solução

Web app de gestão financeira pessoal com:
- Registro de receitas e despesas com categorias
- Dashboard com resumo mensal e gráficos
- Filtros por período e categoria
- Exportação de dados em CSV
- Autenticação por e-mail/senha (Supabase Auth)
- Dados persistidos no Supabase (PostgreSQL com RLS)

## 3. Decisões de Design

| Decisão | Escolha | Motivo |
|---|---|---|
| Rota raiz `/` | Redireciona: logado → dashboard, senão → login | Sem landing page de marketing |
| Fase de UI | Dados mock em memória | Construir toda a UI antes de configurar Supabase |
| Gráficos | Pizza por categoria + Barras 6 meses | Mais contexto histórico e por categoria |
| Arquitetura | Next.js 14 App Router + Server/Client Components | Padrão moderno, migração Supabase cirúrgica |

## 4. Arquitetura

**Stack:**
- Next.js 14 (App Router) + TypeScript
- Tailwind CSS + shadcn/ui
- Recharts (gráficos)
- Supabase (Auth + PostgreSQL + RLS)
- Vercel (deploy)

**Estrutura de pastas:**

```
src/
  app/
    (auth)/
      login/page.tsx
    (dashboard)/
      layout.tsx              ← layout protegido
      page.tsx                ← dashboard
      transacoes/page.tsx     ← lista + CRUD
    layout.tsx
    page.tsx                  ← redirect lógico
  components/
    ui/                       ← shadcn components
    dashboard/                ← DashboardCards, GraficoPizza, GraficoBarras
    transacoes/               ← TabelaTransacoes, FormTransacao, FiltrosTransacoes
  lib/
    mock-data.ts              ← dados simulados + funções CRUD em memória
    types.ts                  ← tipos TypeScript
    utils.ts                  ← formatação moeda, datas, exportação CSV
  middleware.ts               ← proteção de rotas
```

**Contrato de dados (mock → Supabase):**
`mock-data.ts` exporta funções com a mesma assinatura que as futuras funções Supabase:
- `getTransacoes(filtros)` → `Transacao[]`
- `criarTransacao(data)` → `Transacao`
- `atualizarTransacao(id, data)` → `Transacao`
- `deletarTransacao(id)` → `void`
- `getResumoMensal(mes, ano)` → `{ receitas, despesas, saldo }`

Na milestone de integração, apenas `mock-data.ts` é substituído. Os componentes não mudam.

## 5. Modelo de Dados

```typescript
type Categoria =
  | 'Alimentação' | 'Transporte' | 'Moradia' | 'Lazer'
  | 'Saúde' | 'Educação' | 'Salário' | 'Freelance' | 'Outros'

type TipoTransacao = 'receita' | 'despesa'

interface Transacao {
  id: string
  descricao: string
  valor: number          // sempre positivo
  data: string           // ISO 8601: YYYY-MM-DD
  tipo: TipoTransacao
  categoria: Categoria
  usuario_id: string
  criado_em: string
}
```

**Schema Supabase (para milestone de integração):**
```sql
create table transacoes (
  id uuid default gen_random_uuid() primary key,
  descricao text not null,
  valor numeric(10,2) not null check (valor > 0),
  data date not null,
  tipo text not null check (tipo in ('receita', 'despesa')),
  categoria text not null,
  usuario_id uuid references auth.users(id) not null,
  criado_em timestamptz default now()
);

-- Row Level Security
alter table transacoes enable row level security;
create policy "usuarios veem apenas suas transacoes"
  on transacoes for all
  using (auth.uid() = usuario_id);
```

## 6. Telas e Funcionalidades

### Login (`/login`)
- Formulário com e-mail e senha
- Botão "Entrar" — autentica via Supabase Auth
- Link "Criar conta" — cadastro com e-mail e senha
- Erro exibido inline se credenciais inválidas
- Redireciona para `/` após login (que encaminha para dashboard)

### Dashboard (`/`)
- **Cards de resumo** (topo): Receita Total, Despesa Total, Saldo — valores do mês/ano selecionado
- **Seletor de período**: mês + ano, atualiza todos os dados na tela
- **Gráfico de pizza**: distribuição das despesas por categoria, com legenda e tooltip valor/percentual
- **Gráfico de barras**: receitas vs despesas dos últimos 6 meses

### Transações (`/transacoes`)
- **Lista** de transações do período selecionado, ordenadas por data decrescente
- **Filtros**: período (mês/ano), categoria (dropdown), tipo (receita/despesa/todos)
- **Busca**: campo de texto filtra por descrição em tempo real
- **Nova Transação**: botão abre Dialog (modal) com formulário
- **Editar/Excluir**: ícones em cada linha; exclusão pede confirmação
- **Exportar CSV**: baixa as transações atualmente filtradas

### Formulário de Transação (Dialog)
Campos obrigatórios:
- Descrição (texto livre)
- Valor (numérico, positivo)
- Data (date picker)
- Tipo (toggle: Receita / Despesa)
- Categoria (select com 9 opções fixas)

### Navegação
- Sidebar fixa no desktop (Dashboard, Transações, Sair)
- Bottom navigation no mobile
- Logout encerra sessão e redireciona para `/login`

## 7. Visual e Estilo

- **Tema:** Dark mode
- **Paleta:** Fundo cinza escuro (#0f0f0f / #1a1a1a), cards em #262626, acentos verde neon para receitas (#22c55e), vermelho/rosa para despesas (#f43f5e)
- **Tipografia:** Fonte sans-serif (Inter via next/font)
- **Cards:** bordas suaves (rounded-lg), sombra leve
- **Badges de categoria:** cores distintas por categoria
- **Valores:** formatados como BRL (R$ 1.234,56)

**Responsividade:**
- Desktop: sidebar lateral + grid de cards + gráficos lado a lado
- Mobile: bottom nav + cards em coluna + gráficos em largura total + tabela vira lista de cards

## 8. Milestones de Desenvolvimento

| # | Milestone | Entrega |
|---|---|---|
| 1 | Setup do projeto | Next.js + TypeScript + Tailwind + shadcn/ui instalados e rodando |
| 2 | Tipos, mock data e utilitários | `types.ts`, `mock-data.ts` com 20 transações de exemplo, `utils.ts` |
| 3 | Layout e navegação | Root layout, sidebar desktop, bottom nav mobile, middleware mock |
| 4 | Dashboard | Cards de resumo + GraficoPizza + GraficoBarras com dados mock |
| 5 | Transações — lista e filtros | TabelaTransacoes + FiltrosTransacoes + busca + exportar CSV |
| 6 | Transações — CRUD | FormTransacao (criar/editar) + confirmação de exclusão |
| 7 | Tela de login | Formulário visual com validação (sem integração real) |
| 8 | Integração Supabase | Substituir mock por Supabase Auth + queries reais + RLS |
| 9 | Deploy | Publicar na Vercel com variáveis de ambiente do Supabase |

## 9. Fora do Escopo

- Múltiplos usuários / times
- Metas financeiras ou orçamentos por categoria
- Notificações ou alertas
- Importação de extratos bancários
- Categorias customizadas pelo usuário
- Modo claro (light mode)
