# SavePlate Backend - Informações de Deploy

## Status: ✅ FUNCIONANDO LOCALMENTE

### Servidor Local
- **URL**: http://localhost:8787
- **Status**: Rodando com sucesso
- **Banco**: D1 local com dados de exemplo

### Endpoints Testados
- ✅ `GET /` - Health check
- ✅ `GET /api/offers` - Listar ofertas
- ✅ `GET /api/businesses` - Listar estabelecimentos
- ✅ `POST /api/auth/register` - Registro de usuário
- ✅ `POST /api/auth/login` - Login

### Usuário de Teste Criado
- **Email**: teste@saveplate.com
- **Senha**: 123456
- **Role**: user
- **Nome**: Usuario Teste

### Próximos Passos para Deploy em Produção

1. **Configurar Token da Cloudflare com Permissões Corretas**:
   - Acesse: https://dash.cloudflare.com/profile/api-tokens
   - Crie um token com permissões:
     - Zone:Zone:Read
     - Account:Cloudflare Workers:Edit
     - Account:D1:Edit

2. **Criar Banco D1 em Produção**:
   ```bash
   npx wrangler d1 create saveplate-db
   ```

3. **Atualizar wrangler.toml** com o database_id real

4. **Aplicar Migrações em Produção**:
   ```bash
   npx wrangler d1 migrations apply saveplate-db --remote
   ```

5. **Deploy**:
   ```bash
   npm run deploy
   ```

### Configuração do Frontend
Para conectar o frontend ao backend, atualize a URL da API em `services/api.ts`:

```typescript
const API_BASE_URL = 'http://localhost:8787/api'; // Local
// const API_BASE_URL = 'https://saveplate-backend.your-subdomain.workers.dev/api'; // Produção
```

### Estrutura da API
- `/api/auth/*` - Autenticação
- `/api/offers/*` - Ofertas
- `/api/reservations/*` - Reservas
- `/api/reviews/*` - Avaliações
- `/api/businesses/*` - Estabelecimentos
- `/api/admin/*` - Administração

### Banco de Dados
- **Tipo**: D1 (SQLite distribuído)
- **Tabelas**: users, businesses, offers, reservations, reviews, system_logs
- **Dados**: Populado com dados de exemplo em português brasileiro