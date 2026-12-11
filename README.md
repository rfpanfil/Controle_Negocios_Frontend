# Controle de Negócios — Frontend (React + Vite)

Interface web SPA do sistema **Controle de Negócios** (Dashboard comercial, Leads, Propostas, Pipeline Kanban, Follow-Ups, Usuários, Permissões, Configurações e Auditoria).

- **URL única de produção:** `https://controle-negocios.rfpanfil.workers.dev`
- **Repositório Backend:** [Controle_Negocios_Backend](https://github.com/rfpanfil/Controle_Negocios_Backend)

---

## Stack Principal

- **React 19** + **Vite 7** + **React Router 7**
- **Axios** (`withCredentials: true`, interceptador de conversão UTC → fuso local)
- **ECharts** (`echarts-for-react`), **Lucide Icons**, **React Select**, **React Hot Toast**, **XLSX**
- **Playwright** para testes E2E mockados ([`tests/e2e.spec.js`](./tests/e2e.spec.js))

---

## Arquitetura de Produção e Failover (Cloudflare Worker)

Em produção, o frontend e a API operam **na mesma origem** sob o Cloudflare Worker `https://controle-negocios.rfpanfil.workers.dev`:

```text
Navegador ──▶ https://controle-negocios.rfpanfil.workers.dev
                   │
                   ├── SPA (/, /login, /leads, /assets/*...)
                   │      ├── Primário (24/7): Orange Pi RV (servindo a branch estática dist-build)
                   │      └── Backup:          Vercel (controle-negocios-frontend.vercel.app)
                   │
                   └── API (/api/*)
                          ├── Primário (24/7): Orange Pi RV (FastAPI)
                          └── Backup:          Render (controle-negocios-backend.onrender.com)
```

### Roteamento Same-Origin (`/api`)
- [`src/services/api.js`](./src/services/api.js) direciona automaticamente as chamadas para `/api` (mesma origem) quando a aplicação roda em `*.workers.dev` ou `*.vercel.app`, permitindo cookies de sessão `HttpOnly` + `Secure` + `SameSite=Lax` sem bloqueios cross-site. Em desenvolvimento local (`localhost`), continua usando `VITE_API_URL` (padrão `http://localhost:8003`).
- [`vercel.json`](./vercel.json) reescreve `/api/(.*)` para o backend backup no Render e todas as demais rotas para `/index.html`, garantindo funcionamento mesmo em acesso direto à URL da Vercel.

### Build Automático para o Orange Pi (`dist-build`)
Para evitar compilar Node/Vite em `riscv64` na placa, o workflow [`.github/workflows/build-dist.yml`](./.github/workflows/build-dist.yml) executa a cada push na `main`:
1. Instala dependências e gera o bundle de produção com `VITE_API_URL=/api`;
2. Publica apenas os arquivos estáticos de `dist/` em commits fast-forward na branch **`dist-build`**;
3. O timer `systemd` do Orange Pi atualiza automaticamente a pasta estática (`git pull --ff-only origin dist-build`) a cada 5 minutos, enquanto a Vercel continua atualizando o backup automaticamente a partir da `main`.

---

## Execução Local

```bash
npm install
npm run dev
```

Por padrão, o `.env` local aponta para `VITE_API_URL=http://localhost:8003`.

### Build de Produção
```bash
VITE_API_URL=/api npm run build
```

### Testes E2E (Playwright)
```bash
npx playwright test
```
