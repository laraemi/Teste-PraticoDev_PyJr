# Gerenciador de Tarefas (Django + React)

Uma aplicação web completa de gerenciamento de tarefas desenvolvida com React (frontend) e Django REST Framework (backend).

## 🚀 Funcionalidades

### Obrigatórias
- ✅ CRUD completo de Tarefas
- ✅ Sistema de autenticação (registro e login)
- ✅ Marcação de tarefas como concluídas/não concluídas
- ✅ Filtragem de tarefas
- ✅ Paginação de tarefas
- ✅ Frontend em React
- ✅ Backend com Django REST Framework

### Opcionais
- ✅ Criação e gerenciamento de categorias
- ✅ Compartilhamento de tarefas entre usuários
- ✅ Dockerização da aplicação
- ✅ Testes unitários com pytest

## 🏗️ Arquitetura

### Backend (Django REST Framework)
- **Framework**: Django 4.2 + Django REST Framework
- **Banco de dados**: SQLite
- **Autenticação**: JWT (JSON Web Tokens)
- **Estrutura**:
  ```
  backend/
  ├── todo_project/          # Configurações do projeto Django
  ├── tasks/                 # App de tarefas
  ├── users/                 # App de usuários
  ├── categories/            # App de categorias
  └── requirements.txt       # Dependências Python
  ```

### Frontend (React)
- **Framework**: React 18
- **Build tool**: Vite
- **Gerenciamento de estado**: Context API + useReducer
- **Roteamento**: React Router
- **HTTP Client**: Axios
- **UI**: Tailwind CSS
- **Estrutura**:
  ```
  frontend/
  ├── src/
  │   ├── components/        # Componentes reutilizáveis
  │   ├── pages/            # Páginas da aplicação
  │   ├── contexts/         # Contextos React
  │   └── services/         # Serviços de API
  └── package.json          # Dependências Node.js
  ```

## 🛠️ Tecnologias Utilizadas

### Backend
- Python 3.11+
- Django 4.2
- Django REST Framework 3.14
- Django CORS Headers
- Simple JWT
- pytest (testes)

### Frontend
- Node.js 18+
- React 18
- Vite 4
- React Router 6
- Axios
- Tailwind CSS

### DevOps
- Docker
- Docker Compose

## 📋 Pré-requisitos

- Python 3.11+
- Node.js 18+
- Docker e Docker Compose (opcional)

## 🚀 Como Executar

### Opção 1: Execução Local

#### Backend
```bash
# Navegar para o diretório backend
cd backend

# Criar ambiente virtual
python -m venv venv

# Ativar ambiente virtual
# Windows
venv\Scripts\activate
# Linux/Mac
source venv/bin/activate

# Instalar dependências
pip install -r requirements.txt

# Executar migrações
python manage.py migrate

# Criar superusuário (opcional)
python manage.py createsuperuser

# Executar servidor de desenvolvimento
python manage.py runserver
```

#### Frontend
```bash
# Navegar para o diretório frontend
cd frontend

# Instalar dependências
npm install

# Executar servidor de desenvolvimento
npm run dev
```

### Opção 2: Docker (Recomendado)

```bash
# Executar com Docker Compose
docker-compose up --build

# Para executar em background
docker-compose up -d --build
```

## 🌐 Acessos

- **Frontend**: http://localhost:5173
- **Backend API**: http://localhost:8000
- **Admin Django**: http://localhost:8000/admin

## 🧪 Testes

### Backend
```bash
cd backend
pytest
```

### Frontend
```bash
cd frontend
npm test
```

## 📁 Estrutura do Projeto

```
todo-app/
├── backend/                 # Backend Django
│   ├── todo_project/       # Configurações do projeto
│   ├── tasks/              # App de tarefas
│   ├── users/              # App de usuários
│   ├── categories/         # App de categorias
│   ├── requirements.txt    # Dependências Python
│   └── manage.py          # Script de gerenciamento Django
├── frontend/               # Frontend React
│   ├── src/               # Código fonte
│   └── package.json       # Dependências Node.js
├── docker-compose.yml     # Configuração Docker
├── Dockerfile.backend     # Dockerfile do backend
├── Dockerfile.frontend    # Dockerfile do frontend
└── README.md             # Este arquivo
```

## 🎯 Decisões de Design

### Backend
1. **Arquitetura REST**: API RESTful seguindo as melhores práticas
2. **Autenticação JWT**: Tokens JWT para autenticação stateless
3. **Modelos Relacionais**: Relacionamentos entre usuários, tarefas e categorias
4. **Validação**: Validação robusta nos serializers
5. **Permissões**: Sistema de permissões baseado em usuário
6. **Paginação**: Paginação padrão do DRF para listas

### Frontend
1. **Componentes Funcionais**: Uso de hooks e componentes funcionais
2. **Context API**: Gerenciamento de estado global para autenticação
3. **Separação de Responsabilidades**: Componentes, páginas e serviços bem definidos
4. **Responsividade**: Design responsivo com Tailwind CSS
5. **UX/UI**: Interface intuitiva e moderna

### Segurança
1. **CORS**: Configuração adequada de CORS
2. **Validação**: Validação tanto no frontend quanto no backend
3. **Autenticação**: Tokens JWT seguros
4. **Sanitização**: Sanitização de dados de entrada

## 🔧 Configurações

### Variáveis de Ambiente

Todas são opcionais em desenvolvimento. Para mudar os valores padrão, crie um arquivo `.env` no diretório `backend/`:

```env
SECRET_KEY=troque-por-uma-chave-segura
DEBUG=True
ALLOWED_HOSTS=localhost,127.0.0.1
CORS_ALLOWED_ORIGINS=http://localhost:5173,http://127.0.0.1:5173
```

## 📝 API Endpoints

### Autenticação
- `POST /api/auth/register/` - Registrar usuário
- `POST /api/auth/login/` - Login
- `POST /api/auth/logout/` - Logout

### Tarefas
- `GET /api/tasks/` - Listar tarefas
- `POST /api/tasks/` - Criar tarefa
- `GET /api/tasks/{id}/` - Obter tarefa
- `PUT /api/tasks/{id}/` - Atualizar tarefa
- `DELETE /api/tasks/{id}/` - Deletar tarefa
- `PATCH /api/tasks/{id}/toggle/` - Alternar status da tarefa

### Categorias
- `GET /api/categories/` - Listar categorias
- `POST /api/categories/` - Criar categoria
- `GET /api/categories/{id}/` - Obter categoria
- `PUT /api/categories/{id}/` - Atualizar categoria
- `DELETE /api/categories/{id}/` - Deletar categoria

