# Estado do Sistema (STATE.md)

> **Última atualização:** 17/01/2026
> **Contexto:** Pós-Auditoria e Refatoração L2 (Frontend + API Factory)

## 1. Visão Geral
O SavePlate é uma plataforma de redução de desperdício de alimentos. O sistema opera em um monorepo contendo Frontend (React/Vite) e Backend (Cloudflare Workers/Hono).
Recentemente, passou por uma auditoria profunda que resultou na consolidação da documentação, limpeza de secrets e refatoração da estrutura de pastas do frontend.

## 2. Arquitetura Atual
- **Frontend:** React + Vite + TailwindCSS. Código fonte movido para `src/`.
- **Backend:** Cloudflare Workers + Hono + D1. Localizado em `backend/`.
- **Integração:** Factory Pattern em `src/services/api.ts` controla o uso de Mock vs Real via `VITE_USE_MOCK`.

## 3. Decisões Recentes (ADRs Implícitos)
- **Consolidação de Docs:** Toda documentação técnica centralizada em `/docs/_consolidated`.
- **Refatoração Frontend:** Todos os artefatos de código (`components`, `services`, `App.tsx`) foram movidos da raiz para `src/`.
- **API Factory:** O script `switch-api.cjs` foi depreciado e removido em favor de uma injeção de dependência baseada em variáveis de ambiente.
- **Testes:** Setup inicial de Vitest configurado com Smoke Tests ativos.

## 4. Próximos Passos (Roadmap)
1.  **[L2] Ampliação de Testes:** Aumentar cobertura para componentes de UI e hooks.
2.  **[L2] Backend Refactor:** Avaliar se o backend deve ser movido para `src/backend` ou mantido isolado, padronizando o monorepo.
3.  **[L1] Rotação de Secrets:** As chaves do Stripe expostas no histórico devem ser regeneradas.

## 5. Riscos Conhecidos
- **Secrets no Histórico:** Chaves antigas ainda estão no `git log`. Risco de segurança se o repo for vazado.
- **Deploy Manual:** O processo de deploy ainda depende de comandos manuais e não está totalmente automatizado via CI/CD.
