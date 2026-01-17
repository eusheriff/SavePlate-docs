# SavePlate Backend API

Backend da aplicação SavePlate usando Cloudflare Workers, D1 Database e Hono framework.

## Tecnologias

- **Cloudflare Workers**: Serverless runtime
- **D1 Database**: SQLite distribuído da Cloudflare
- **Hono**: Framework web rápido e leve
- **TypeScript**: Tipagem estática
- **JWT**: Autenticação
- **Stripe**: Processamento de pagamentos

## Configuração

### 1. Instalar dependências
```bash
npm install
```

### 2. Configurar Cloudflare
```bash
# Login na Cloudflare
npx wrangler login

# Criar banco D1
npx wrangler d1 create saveplate-db
```

### 3. Atualizar wrangler.toml
Substitua `your-database-id-here` pelo ID do banco criado.

### 4. Executar migrações
```bash
# Aplicar migrações
npx wrangler d1 migrations apply saveplate-db

# Para ambiente local
npx wrangler d1 migrations apply saveplate-db --local
```

### 5. Configurar variáveis de ambiente
No arquivo `wrangler.toml`, configure:
- `JWT_SECRET`: Chave secreta para JWT
- `STRIPE_SECRET_KEY`: Chave secreta do Stripe
- `STRIPE_WEBHOOK_SECRET`: Secret do webhook do Stripe

## Desenvolvimento

```bash
# Executar em modo desenvolvimento
npm run dev

# Deploy para produção
npm run deploy
```

## Endpoints da API

### Autenticação
- `POST /api/auth/register` - Registro de usuário
- `POST /api/auth/login` - Login
- `GET /api/auth/me` - Verificar token

### Ofertas
- `GET /api/offers` - Listar ofertas disponíveis
- `GET /api/offers/:id` - Buscar oferta por ID
- `POST /api/offers` - Criar oferta (business)
- `PUT /api/offers/:id` - Atualizar oferta (business/admin)
- `DELETE /api/offers/:id` - Deletar oferta (business/admin)

### Reservas
- `POST /api/reservations` - Criar reserva (user)
- `GET /api/reservations/user` - Reservas do usuário (user)
- `GET /api/reservations/business` - Reservas do estabelecimento (business)
- `PUT /api/reservations/:id/status` - Atualizar status da reserva

### Avaliações
- `POST /api/reviews` - Criar avaliação (user)
- `GET /api/reviews/business/:businessId` - Avaliações do estabelecimento
- `GET /api/reviews/user` - Avaliações do usuário (user)
- `DELETE /api/reviews/:id` - Deletar avaliação (user/admin)

### Estabelecimentos
- `GET /api/businesses` - Listar estabelecimentos
- `GET /api/businesses/:id` - Buscar estabelecimento por ID
- `POST /api/businesses` - Criar estabelecimento (business)
- `PUT /api/businesses/:id` - Atualizar estabelecimento (business/admin)
- `GET /api/businesses/my/profile` - Perfil do estabelecimento (business)
- `GET /api/businesses/:id/offers` - Ofertas do estabelecimento

### Admin
- `GET /api/admin/stats` - Estatísticas globais
- `GET /api/admin/users` - Listar usuários
- `DELETE /api/admin/users/:id` - Deletar usuário
- `GET /api/admin/offers` - Listar todas as ofertas
- `GET /api/admin/reservations` - Listar todas as reservas
- `GET /api/admin/logs` - Logs do sistema
- `GET /api/admin/businesses` - Listar estabelecimentos

## Estrutura do Banco

### Tabelas
- `users` - Usuários do sistema
- `businesses` - Estabelecimentos
- `offers` - Ofertas de comida
- `reservations` - Reservas dos usuários
- `reviews` - Avaliações dos estabelecimentos
- `system_logs` - Logs de ações do sistema

## Autenticação

A API usa JWT para autenticação. Inclua o token no header:
```
Authorization: Bearer <token>
```

## Roles de Usuário

- `user`: Consumidor final
- `business`: Proprietário de estabelecimento
- `admin`: Administrador do sistema

## Pagamentos

Integração com Stripe para processamento de pagamentos:
- Taxa Stripe: 3.49% + R$0.50
- Taxa SavePlate: 12%
- Valor repassado ao estabelecimento: Valor total - taxas

## Deploy

O backend é automaticamente deployado no Cloudflare Workers quando você executa:
```bash
npm run deploy
```

A API ficará disponível em: `https://saveplate-backend.your-subdomain.workers.dev`