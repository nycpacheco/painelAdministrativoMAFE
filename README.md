# Painel Administrativo — MAFE (Maturidade Feliz)

Sistema web administrativo do projeto de extensão universitária **MAFE — Maturidade Feliz** (equipe de vôlei adaptado para a terceira idade), desenvolvido para gerenciar de forma centralizada os conteúdos exibidos no **site público** da equipe.

O projeto é composto por:
- **Front-end em ReactJS (Vite):** interface administrativa protegida por autenticação, organizada em abas de gerenciamento.
- **Back-end em Python (Flask + SQLAlchemy):** API REST responsável pelas regras de negócio, autenticação por token e persistência em banco de dados relacional **MySQL / TiDB**.

> **Integração com o Site Público:** o painel administrativo realiza operações completas de leitura e escrita (**CRUD**) sobre o mesmo banco de dados externo consultado pelo site público (`categorias_galeria`, `midias`, `apoiadores` e `estatisticas_grupo`).

---

## Sumário

1. [Como o Sistema Funciona](#1-como-o-sistema-funciona)
2. [Estrutura do Banco de Dados](#2-estrutura-do-banco-de-dados)
3. [Bibliotecas e Tecnologias Utilizadas](#3-bibliotecas-e-tecnologias-utilizadas)
4. [Pré-requisitos](#4-pré-requisitos)
5. [Como Instalar e Executar em Outra Máquina](#5-como-instalar-e-executar-em-outra-máquina)
6. [Como Utilizar a API](#6-como-utilizar-a-api)
7. [Build para Produção](#7-build-para-produção)

---

## 1. Como o Sistema Funciona

1. **Acesso e Autenticação (`/login` → `/admin`):**
   - A coordenação acessa `/login` e envia usuário e senha para `POST /api/login`.
   - O back-end valida o usuário (`ADMIN_USER`) e compara a senha com o hash seguro armazenado em `ADMIN_PASSWORD_HASH` (via `werkzeug.security.check_password_hash`).
   - Se válidos, gera um token assinado com expiração de **8 horas** (`itsdangerous.URLSafeTimedSerializer`), que o front-end salva no `localStorage` (`mafe_token`).
   - Ao acessar `/admin`, o componente `ProtectedRoute` consulta `GET /api/auth/me` antes de liberar o painel.
   - Todas as rotas `/api/admin/*` são protegidas no servidor pelo hook `@app.before_request`, exigindo o cabeçalho `Authorization: Bearer <token>`.

2. **Módulos do Painel (`AdminDashboard`):**
   - **Mídias (Galeria):** cadastro, listagem, busca, filtros dinâmicos (categoria, ano, tipo e status), pré-visualização, edição, ativação/ocultação e exclusão permanente de fotos e vídeos.
   - **Categorias:** criação, edição inline e exclusão de categorias vinculadas às mídias (com bloqueio `ON DELETE RESTRICT` caso existam mídias associadas).
   - **Apoiadores:** gerenciamento de patrocinadores e parceiros (nome, descrição, URL da logomarca, URL do site/Maps e visibilidade).
   - **Estatísticas:** consulta e atualização do número de participantes ativos e torneios disputados (mantendo `ano_fundacao = 2019`).

3. **Armazenamento de Mídias:**
   - O painel **não realiza upload de arquivos binários** (`multipart/form-data`).
   - Fotos e vídeos (como links diretos de imagem ou URLs do YouTube) são validados no formato `http://` ou `https://` e gravados no banco apenas como referências em texto (`url_midia` e `logo_url`).

4. **Comunicação Front-end ↔ Back-end:**
   - Todas as chamadas HTTP do front-end são centralizadas em `src/services/api.js` usando `fetch` nativo, timeout de 15 segundos (`AbortController`) e envio automático do cabeçalho `Authorization: Bearer <token>`.
   - A variável `USAR_STORAGE_CONTINGENCIA` controla o modo de operação: com `false` (padrão de produção), falhas de conexão são exibidas diretamente ao usuário sem simular dados no `localStorage`.

---

## 2. Estrutura do Banco de Dados

O script `schema.sql` define **4 tabelas relacionais** (`ENGINE=InnoDB`, `utf8mb4`):

| Tabela | Descrição | Relacionamentos / Restrições |
|---|---|---|
| `categorias_galeria` | Categorias usadas para classificar as mídias e filtros no site público | `id` (PK), `nome` (`UNIQUE`) |
| `midias` | Fotos e vídeos da galeria (`foto` ou `video`), ano, visualizações, status `ativo` e `criado_em` | `categoria_id` (FK → `categorias_galeria.id`, `ON DELETE RESTRICT ON UPDATE CASCADE`) |
| `apoiadores` | Parceiros e patrocinadores do grupo (`nome_empresa`, `descricao`, `logo_url`, `site_url`, `visualizacoes`, `ativo`) | `id` (PK) |
| `estatisticas_grupo` | Métricas exibidas no site (`quantidade_participantes`, `quantidade_torneios`, `ano_fundacao`) | `id` (PK) |

---

## 3. Bibliotecas e Tecnologias Utilizadas

### Back-end (API Python / Flask)

Declaradas em `requirements.txt`:

| Biblioteca | Versão | Finalidade |
|---|---|---|
| `Flask` | `3.0.3` | Microframework web para criação das rotas REST e hooks de requisição |
| `Flask-SQLAlchemy` | `3.1.1` | ORM para mapeamento das tabelas (`Categoria`, `Midia`, `Apoiador`, `EstatisticaGrupo`) |
| `Flask-Cors` | `4.0.1` | Configuração de CORS para permitir chamadas do front-end React (`/api/*`) |
| `PyMySQL` | `1.1.1` | Driver Python para conexão com MySQL / TiDB |
| `Werkzeug` | `3.0.3` | Geração e verificação de hash de senha (`generate_password_hash` / `check_password_hash`) |
| `cryptography` | `42.0.8` | Suporte criptográfico exigido por conexões SSL/TLS ao banco em nuvem |
| `gunicorn` | — | Servidor WSGI para execução da API Python em produção (Linux/Render) |
| `python-dotenv` | — | Carregamento de variáveis de ambiente a partir do arquivo `.env` |

> Também são utilizados `itsdangerous` (dependência do Flask, para tokens temporários `URLSafeTimedSerializer`) e módulos padrão do Python (`os`, `functools`, `abc`, `datetime`, `urllib.parse`).

### Front-end (ReactJS / Vite)

Declaradas em `package.json`:

| Biblioteca | Versão | Finalidade |
|---|---|---|
| `react` | `^19.0.1` | Construção da interface declarativa com componentes funcionais e Hooks (`useState`, `useEffect`, `useCallback`) |
| `react-dom` | `^19.0.1` | Renderização da árvore React no DOM do navegador |
| `react-router-dom` | `^7.18.5` | Roteamento SPA (`/login`, `/admin`), proteção de rota (`Outlet`, `Navigate`) e navegação (`useNavigate`) |
| `vite` | `^8.3.0` | Bundler e servidor de desenvolvimento front-end |
| `@vitejs/plugin-react` | `^6.1.1` | Plugin oficial do Vite para compilação JSX/React |
| `CSS Modules` | Nativo do Vite | Estilização isolada por componente (`*.module.css`) |

*(Observação: caso o repositório clonado contenha também o servidor auxiliar `server.ts` para testes locais em Node.js sem Python/MySQL, o `package.json` inclui `express`, `dotenv`, `tsx` e `typescript` para esse modo de execução.)*

---

## 4. Pré-requisitos

Antes de iniciar em uma nova máquina, certifique-se de ter instalado:

- **Git**
- **Python 3.10+** e `pip`
- **Node.js 18+** (recomendado 20+ ou 22+) e `npm`
- **Banco de Dados MySQL 8.0+ / MariaDB** local **ou** instância gratuita em nuvem compatível (ex.: **TiDB Cloud**, **Aiven**, **Railway**).

---

## 5. Como Instalar e Executar em Outra Máquina

### Passo 1 — Clonar o repositório

```bash
git clone <URL_DO_REPOSITORIO_GITHUB>
cd <PASTA_DO_PROJETO>
```

---

### Passo 2 — Configurar o Banco de Dados (MySQL / TiDB)

1. Crie o banco e as tabelas executando o arquivo `schema.sql` no seu cliente SQL (MySQL Workbench, DBeaver ou SQL Console do provedor em nuvem):
   - Ele cria a base `mafe_db`, as 4 tabelas (`categorias_galeria`, `midias`, `apoiadores`, `estatisticas_grupo`), índices e dados iniciais de categorias e estatísticas.
2. Alternativamente, você pode usar o script Python `criar_db.py` após configurar o `.env` do back-end (Passo 3):
   ```bash
   python criar_db.py
   ```

> **Nota sobre SSL em nuvem:** o arquivo `config.py` já configura `pool_pre_ping=True`, `pool_recycle=280` e verificação SSL (`ssl_verify_cert=True`) exigida pelo TiDB Cloud, além de converter automaticamente prefixos `mysql://` para `mysql+pymysql://`. Caso utilize MySQL local **sem SSL**, ajuste `connect_args` em `config.py` se o servidor local recusar TLS.

---

### Passo 3 — Instalar e Executar o Back-end (API Python / Flask)

Entre na pasta do back-end (caso esteja separado em `backend/` no seu repositório, execute `cd backend`):

1. **Criar e ativar o ambiente virtual (`venv`):**

   - **Linux / macOS:**
     ```bash
     python3 -m venv venv
     source venv/bin/activate
     ```
   - **Windows (PowerShell):**
     ```powershell
     python -m venv venv
     .\venv\Scripts\Activate.ps1
     ```

2. **Instalar as dependências Python:**
   ```bash
   pip install -r requirements.txt
   ```

3. **Gerar o hash da senha administrativa:**
   ```bash
   python gerar_senha.py
   ```
   Digite a senha desejada no terminal e copie o hash gerado.

4. **Criar o arquivo `.env` na pasta do back-end:**
   ```env
   DATABASE_URL=mysql+pymysql://<USUARIO>:<SENHA>@<HOST>:<PORTA>/mafe_db
   SECRET_KEY=<CHAVE_SECRETA_LONGA_E_ALEATORIA>
   ADMIN_USER=coordenacao
   ADMIN_PASSWORD_HASH=<HASH_GERADO_PELO_SCRIPT>
   FRONTEND_URL=http://localhost:5173
   PORT=5000
   ```
   - `FRONTEND_URL`: endereço do front-end React para liberação no CORS (o código já inclui `http://localhost:5173` por padrão; se rodar o Vite em outra porta, como `3000`, defina `FRONTEND_URL=http://localhost:3000`).

5. **Iniciar a API Flask:**
   ```bash
   python app.py
   ```
   A API ficará disponível em `http://localhost:5000` (teste em `http://localhost:5000/api/status`).

   *(Em ambiente Linux de produção, utiliza-se `gunicorn app:app`.)*

---

### Passo 4 — Instalar e Executar o Front-end (ReactJS)

Abra um **novo terminal** na pasta do front-end (na raiz do projeto ou em `frontend/`, conforme a organização da sua branch):

1. **Instalar as dependências Node.js:**
   ```bash
   npm install
   ```

2. **Configurar a URL da API:**
   Crie ou edite o arquivo `.env` na pasta do front-end apontando para a API Flask iniciada no Passo 3:
   ```env
   VITE_API_URL=http://localhost:5000
   ```
   > Verifique em `src/services/api.js` se `USAR_STORAGE_CONTINGENCIA` está como `false` para consumir o banco real (altere para `true` apenas se quiser testar a interface sem back-end).

3. **Iniciar o servidor de desenvolvimento Vite:**
   - Se o `package.json` usar `"dev": "vite"`:
     ```bash
     npm run dev
     ```
   - Se o repositório estiver na configuração híbrida com `server.ts` (`"dev": "tsx server.ts"`) e você quiser rodar o **Vite conectado à API Flask**:
     ```bash
     npx vite
     ```
     *(Nesse caso, garanta que `FRONTEND_URL` no `.env` do Flask corresponda à porta exibida pelo Vite, como `http://localhost:3000` ou `http://localhost:5173`.)*

4. **Acessar no navegador:**
   Abra o endereço exibido no terminal (ex.: `http://localhost:5173/login` ou `http://localhost:3000/login`) e entre com `ADMIN_USER` e a senha configurada no Passo 3.

---

## 6. Como Utilizar a API

Todas as respostas da API seguem o formato JSON padronizado:

```json
{
  "sucesso": true,
  "success": true,
  "dados": {},
  "mensagem": "Descrição do resultado."
}
```

### Mapa de Endpoints

#### Rotas Públicas e Autenticação
| Método | Rota | Autenticação | Função |
|---|---|---|---|
| `GET` | `/api/status` | Não | Healthcheck da API (`servidor: "online"`) |
| `POST` | `/api/login` | Não | Recebe `{ "usuario", "senha" }` e retorna `{ "usuario", "token" }` |
| `GET` | `/api/auth/me` | `Bearer <token>` | Valida o token atual e retorna `{ "usuario" }` |

#### Rotas Administrativas (exigem header `Authorization: Bearer <token>`)
| Método | Rota | Função |
|---|---|---|
| `GET` | `/api/admin/categorias` | Lista todas as categorias ordenadas por `id` |
| `POST` | `/api/admin/categorias` | Cadastra nova categoria (`{ "nome" }`) |
| `PUT` | `/api/admin/categorias/<id>` | Atualiza o nome de uma categoria |
| `DELETE` | `/api/admin/categorias/<id>` | Exclui uma categoria (bloqueado se houver mídias vinculadas) |
| `GET` | `/api/admin/midias` | Lista todas as mídias (ativas e inativas) |
| `POST` | `/api/admin/midias` | Cadastra nova mídia (`titulo`, `url_midia`, `categoria_id`, `descricao`, `tipo_midia`, `ano`) |
| `PUT` | `/api/admin/midias/<id>` | Edita os dados e/ou status `ativo` de uma mídia |
| `DELETE` | `/api/admin/midias/<id>` | Exclui permanentemente uma mídia |
| `PATCH` | `/api/admin/midias/<id>/status` | Alterna o booleano `ativo` de uma mídia |
| `GET` | `/api/admin/apoiadores` | Lista todos os apoiadores |
| `POST` | `/api/admin/apoiadores` | Cadastra novo apoiador (`nome_empresa`, `logo_url`, `descricao`, `site_url`) |
| `PUT` | `/api/admin/apoiadores/<id>` | Atualiza um apoiador |
| `DELETE` | `/api/admin/apoiadores/<id>` | Exclui permanentemente um apoiador |
| `PATCH` | `/api/admin/apoiadores/<id>/status` | Alterna o booleano `ativo` de um apoiador |
| `GET` | `/api/admin/estatisticas` | Obtém as estatísticas do grupo (`quantidade_participantes`, `quantidade_torneios`, `ano_fundacao`) |
| `PUT` | `/api/admin/estatisticas` | Atualiza os contadores do grupo |

### Exemplos de Requisição (`curl`)

**1. Verificar status da API:**
```bash
curl http://localhost:5000/api/status
```

**2. Fazer login para obter o token:**
```bash
curl -X POST http://localhost:5000/api/login \
  -H "Content-Type: application/json" \
  -d '{"usuario":"coordenacao","senha":"<SUA_SENHA>"}'
```

**3. Cadastrar uma nova mídia (usando o token obtido):**
```bash
curl -X POST http://localhost:5000/api/admin/midias \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <SEU_TOKEN>" \
  -d '{
    "categoria_id": 1,
    "titulo": "Treino de Terça-feira",
    "descricao": "Registro da equipe em quadra.",
    "url_midia": "https://exemplo.com/foto.jpg",
    "tipo_midia": "foto",
    "ano": 2026
  }'
```

---

## 7. Build para Produção

- **Front-end (React / Vite):**
  ```bash
  npm run build
  ```
  Gera os arquivos estáticos otimizados na pasta `dist/`, configurando `VITE_API_URL` no ambiente de build (ex.: Vercel ou Render) para apontar para a URL pública da API Flask.

- **Back-end (Flask):**
  Execução recomendada com Gunicorn:
  ```bash
  gunicorn app:app --bind 0.0.0.0:$PORT
  ```
