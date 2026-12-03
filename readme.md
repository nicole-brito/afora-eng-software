# Afora

**Conectando pessoas no mundo real.**

O Afora é um aplicativo que conecta jovens de 18 a 28 anos a clubes e encontros presenciais perto de onde moram, por exemplo: clubes de leitura, corrida, jogos de tabuleiro, voluntariado e outros. A ideia é usar a tecnologia como ponte para o mundo real: o usuário descobre um clube, confirma presença, faz check-in no encontro e continua a conversa com o grupo depois.

Projeto final da disciplina de Engenharia de Software do curso de Análise e Desenvolvimento de Sistemas (ADS).

## Vídeo da apresentação

[Assista no Google Drive](https://drive.google.com/file/d/17XkGiJjX5gbLRs0y4xmj8UD1ovO64ZA2/view?usp=drive_link)

## O problema

Jovens adultos vivem conectados, mas sentem falta de vínculos presenciais. A cada mudança de fase (cidade nova, fim da faculdade, emprego novo) se perde a estrutura social que facilitava fazer amigos. Além disso, achar um grupo com interesses parecidos e aparecer sozinho num encontro com desconhecidos é uma barreira real, principalmente para mulheres.

Apps como Timeleft, Meetup e Bumble BFF resolvem partes do problema, mas nenhum reúne entrada acessível, curadoria e um ambiente seguro para quem chega sozinho. É nessa lacuna que o Afora atua.

## Funcionalidades

| Funcionalidade | Descrição | Status |
| --- | --- | --- |
| Cadastro e login | Conta com verificação de maioridade | MVP |
| Interesses | Escolha de pelo menos três interesses e do bairro | MVP |
| Descoberta de clubes | Clubes filtrados por interesse e localização | MVP |
| Confirmação de presença | Reserva de vaga em grupos de tamanho controlado | MVP |
| Check-in por QR Code | Registro de presença real pela câmera do celular | MVP |
| Chat do clube | Conversa do grupo depois do encontro | MVP |
| Denúncia e bloqueio | Moderação e segurança dos participantes | MVP |
| Gamificação | Pontos por check-in trocáveis por itens da mascote Aforinha | Versão seguinte |
| Voluntariado | Clubes de ação social ligados a ONGs | Versão seguinte |

## Tecnologias

- **App:** React Native com Expo e Expo Router (TypeScript)
- **Estilo:** NativeWind (Tailwind CSS)
- **Estado e dados:** Zustand e TanStack Query
- **Formulários e validação:** React Hook Form e Zod
- **Back-end:** Supabase (autenticação, PostgreSQL com Row Level Security e mensagens em tempo real)
- **Testes:** Jest e React Native Testing Library

## Estrutura do repositório

```
afora/
├── src/
│   ├── app/          rotas e telas (Expo Router)
│   ├── components/   componentes reutilizáveis
│   ├── features/     módulos por funcionalidade (ex.: auth)
│   ├── hooks/        hooks compartilhados
│   ├── lib/          configuração de clientes (Supabase etc.)
│   ├── constants/    cores, textos e valores fixos
│   ├── types/        tipos TypeScript
│   └── utils/        funções auxiliares
├── supabase/
│   └── migrations/   estrutura e regras de acesso do banco
├── assets/           imagens e fontes
├── __mocks__/        mocks usados nos testes
└── README.md
```

## Como rodar

### Pré-requisitos

- Node.js 18 ou superior
- Um projeto no [Supabase](https://supabase.com)
- App Expo Go no celular, ou um emulador Android/iOS

### Passo a passo

1. Clone o repositório e instale as dependências:

   ```bash
   git clone https://github.com/nicole-brito/afora.git
   cd afora
   npm install
   ```

2. Crie o arquivo `.env` a partir do exemplo e preencha com os dados do seu projeto Supabase:

   ```bash
   cp .env.example .env
   ```

   ```
   EXPO_PUBLIC_SUPABASE_URL=https://seu-projeto.supabase.co
   EXPO_PUBLIC_SUPABASE_ANON_KEY=sua-chave-anon
   ```

3. Aplique as migrations da pasta `supabase/migrations` no seu banco (pelo SQL Editor do Supabase ou pela Supabase CLI com `supabase db push`).

4. Inicie o app:

   ```bash
   npm start        # abre o Expo; escaneie o QR Code com o Expo Go
   npm run android  # emulador Android
   npm run ios      # simulador iOS
   npm run web      # navegador
   ```

### Testes e lint

```bash
npx jest
npm run lint
```

## Modelo de dados

As principais tabelas do banco são:

| Tabela | O que guarda |
| --- | --- |
| `users` | Perfil dos usuários |
| `clubs` | Clubes temáticos |
| `memberships` | Quem participa de cada clube |
| `events` | Encontros agendados de cada clube |
| `rsvps` | Confirmações de presença |
| `attendances` | Check-ins realizados nos encontros |
| `badges` / `badge_events` | Conquistas e gamificação |

O acesso aos dados é restrito por usuário com Row Level Security.

## Fluxo de trabalho com Git

| Branch | Uso |
| --- | --- |
| `main` | Versão estável. Só recebe alterações por Pull Request. |
| `develop` | Junta as funcionalidades da sprint. |
| `feature/<nome>` | Uma funcionalidade por branch (ex.: `feature/confirmar-presenca`). |
| `docs/<nome>` | Alterações só de documentação. |
| `fix/<nome>` | Correções de falhas encontradas nos testes. |

As mensagens de commit seguem o padrão `tipo: descrição`, por exemplo:

```
feat: implementa confirmação de presença
docs: adiciona requisitos e regras de negócio
fix: bloqueia confirmação em encontro lotado
test: adiciona casos de teste CT01 a CT09
```

Cada mudança entra por Pull Request, revisado por outro integrante antes do merge. As entregas são marcadas com tags: `v0.1` (problema e requisitos), `v0.2` (modelagem e protótipo) e `v1.0` (entrega final).

## Equipe

| Integrante | Papel |
| --- | --- |
| Beatriz Braz Luna Pacheco | Product Owner |
| Erica Rolim Bezerra | Pesquisa com usuários, análise de dados e testes |
| Mateus Coripio Martins da Silva | Design de telas e front-end |
| Nicole Maria Brito Silva | Scrum Master e back-end |
