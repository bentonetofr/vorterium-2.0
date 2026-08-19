# Vorterium — Arquitetura e roadmap

Este documento é o contrato de evolução do Vorterium. A aplicação será construída fase a fase; cada fase termina com validação e um commit no Git.

## Princípios

- Next.js 14, App Router e TypeScript.
- Supabase é a fonte de autenticação e persistência.
- O acesso a dados deve ser protegido no banco por Row Level Security, além das verificações na interface.
- Um usuário pode ser mestre em uma campanha e jogador em outra.
- Sistemas de RPG são extensíveis: regras de ficha e rolagem não devem ficar acopladas à tela principal.
- A identidade visual usa azul-escuro, dourado, heading serifado e corpo sans-serif confortável para sessões longas.

## Modelo de dados obrigatório

As entidades de produto são `profiles`, `rpg_systems`, `campaigns`, `campaign_members` e `character_sheets`. As migrations e as políticas de RLS serão adicionadas antes da implementação das telas que dependem delas.

O esquema detalhado e as políticas devem ser tratados como contrato único entre aplicação e banco. Nenhuma tela deve contornar as políticas usando credenciais privilegiadas no cliente.

## Fases

### Fase 0 — Fundação

- Criar a aplicação Next.js 14 com App Router.
- Configurar TypeScript, Tailwind, shadcn/ui e aliases.
- Definir a identidade inicial Vorterium.
- Preparar os clientes Supabase para browser, servidor e middleware.
- Registrar o contrato arquitetural e deixar o projeto executável localmente.

### Fase 1 — Identidade e autenticação

- Login com Supabase Auth.
- Google e demais provedores habilitados no projeto Supabase.
- Criação e atualização de `profiles`.
- Proteção das rotas privadas.

### Fase 2 — Campanhas e convites

- Dashboard separado entre campanhas como jogador e como mestre.
- Criação de campanha com seleção de `rpg_systems`.
- Convites por link e gerenciamento de `campaign_members`.
- Tela de convites pendentes para aceitar ou recusar.

### Fase 3 — Sistemas e fichas

- Contrato de sistema extensível.
- Fichas em `character_sheets`.
- Ficha própria editável pelo jogador.
- Visão e edição das fichas dos jogadores pelo mestre.
- Cálculos derivados definidos pelo sistema.

### Fase 4 — Rolador de dados

- Botão fixo sempre visível.
- Interface adaptada ao sistema ativo.
- Dados, modificadores, vantagem/desvantagem e histórico conforme o contrato do sistema.

### Fase 5 — Experiência de campanha

- Sessões, notas e refinamentos de navegação.
- Estados vazios, feedbacks, responsividade e acessibilidade.
- Revisão de permissões e testes dos fluxos principais.

### Fase 6 — Preparação para produção

- Validação final de build, variáveis e migrations.
- Revisão de RLS e observabilidade básica.
- Deploy na Vercel e checklist operacional.

## Pendências de arquitetura

O arquivo de arquitetura original citado no briefing não estava presente na base recebida. Por isso, esta primeira versão registra os nomes obrigatórios das entidades e os princípios do briefing, mas não inventa colunas ou políticas SQL. O esquema detalhado deve ser confirmado antes da Fase 1.
