# Desafio Técnico Júnior - LawyerTask API & Web Integration

## Visão Geral

Você foi contratado para desenvolver um sistema simples de gestão de tarefas que se integra com o sistema existente **LawyerTask**.  
O desafio envolve criar uma **API REST básica** e uma **interface web simples**, demonstrando habilidades fundamentais em desenvolvimento web, programação e integração de sistemas.

---

## Objetivo

Desenvolver um módulo básico de gestão de tarefas que permita:

- Criar, visualizar, editar e excluir tarefas
- Associar tarefas a clientes
- Definir prioridades simples
- Listar tarefas
- Interface web funcional

---

## Arquitetura Esperada

### Backend (**lawertask-api**)
- **Framework:** NestJS com TypeScript
- **Banco de Dados:** PostgreSQL com Prisma ORM
- **Autenticação:** JWT básico
- **Validação:** class-validator básico
- **Documentação:** Swagger básico

### Frontend (**lawertask-web**)
- **Framework:** Next.js 14 com TypeScript
- **UI:** Tailwind CSS + HTML básico
- **Estado:** useState / useEffect
- **Formulários:** HTML forms básicos
- **HTTP:** Axios ou fetch

---

## Requisitos Técnicos

### 1. API REST (Backend) — Requisitos Mínimos

#### Endpoints obrigatórios
```
POST   /api/tasks      - Criar tarefa
GET    /api/tasks      - Listar tarefas
GET    /api/tasks/:id  - Buscar tarefa por ID
PUT    /api/tasks/:id  - Atualizar tarefa
DELETE /api/tasks/:id  - Excluir tarefa
```

#### Funcionalidades mínimas
- CRUD básico de tarefas
- Validação simples de dados obrigatórios
- Autenticação JWT básica (login/logout)
- Relacionamento com **Client** (buscar clientes existentes)

#### Estrutura de dados mínima
```typescript
interface Task {
  id: string;
  title: string;
  description: string;
  status: 'todo' | 'doing' | 'done';
  priority: 'low' | 'medium' | 'high';
  dueDate: Date;
  clientId: string;
  createdAt: Date;
  updatedAt: Date;
}
```

---

### 2. Interface Web (Frontend) — Requisitos Mínimos

#### Páginas obrigatórias
```
/tasks         - Lista de tarefas
/tasks/new     - Criar nova tarefa
/tasks/[id]    - Visualizar/editar tarefa
```

#### Componentes mínimos
- **TaskList** — Lista simples de tarefas (tabela ou cards)
- **TaskForm** — Formulário de criação/edição
- **TaskCard** — Card de visualização simples

#### Funcionalidades mínimas
- Interface responsiva básica
- Formulários funcionais (HTML forms)
- Navegação entre páginas
- Tratamento de erros básico (alert/console)

---

### 3. Integração e Segurança — Requisitos Mínimos

#### Autenticação
- JWT tokens básicos
- Login/logout funcional
- Proteção de rotas simples

#### Validação
- Validação básica no frontend (HTML5 validation)
- Validação no backend (class-validator básico)

---

## Testes — Requisitos Mínimos

### Backend
- Testes básicos para 2 endpoints principais
- Testes de validação simples
- Testes automatizados unitários para todas as camadas (exceto REST)

### Frontend
- Testes básicos para 1 componente principal

---

## Dashboard Simples — Requisitos Mínimos

### Estatísticas Básicas
- Total de tarefas
- Tarefas por status (todo, doing, done)

### Visualizações
- Cards com números simples
- Lista simples de estatísticas

---

## Entrega

### 1. Repositório
- Código fonte funcional
- README com instruções básicas
- Screenshots da interface

### 2. Documentação
- `README.md` com setup básico
- `CHANGELOG.md` com evoluções das releases
- Comentários no código (não muito verbosos)
- Instruções de execução

### 3. Deploy
- Backend: Deploy simples (Railway, Render)
- Frontend: Deploy em Vercel
- Database: PostgreSQL básico

---

## Critérios de Avaliação

### Funcional (70%) — Requisitos Mínimos
- CRUD implementado
- Interface funcional e responsiva
- Integração backend/frontend
- Código funcional
- Autenticação funcionando

### Técnico (20%) — Organização
- Código organizado e legível
- Estrutura de pastas adequada
- Uso correto das tecnologias básicas
- Tratamento de erros básico

### Documentação (10%) — Clareza
- README claro
- Comentários no código
- Instruções de execução

---

## Stack Tecnológica — Requisitos Mínimos

### Backend
- NestJS + TypeScript
- Prisma + PostgreSQL
- JWT básico
- class-validator básico
- Swagger básico

### Frontend
- Next.js 14 + TypeScript
- Tailwind CSS
- useState/useEffect
- HTML forms
- Axios ou fetch

---

## Prazo e Entrega
- **Prazo final:** 5 dias (Entrega dia 02/08 — sábado até às 15:00h)
- **Entrega:** Repositório GitHub público
- **Apresentação:** 20 minutos explicando a solução

---

## Bônus (Perfil Pleno)

### Funcionalidades Avançadas (PLUS)
- Filtros por status, prioridade, cliente
- Busca por título
- Ordenação por data
- Paginação simples
- Upload de arquivos (PDF, imagens)
- Sistema de notificações (toast)
- Dashboard com gráficos (Chart.js)
- Exportação CSV/PDF
- Templates de tarefas
- Automação de lembretes

### Técnicas Avançadas (PLUS)
- React Query para gerenciamento de estado
- React Hook Form + Zod para formulários
- Radix UI para componentes
- Testes abrangentes (unit, integration, e2e)
- Docker para containerização
- CI/CD com GitHub Actions
- WebSocket para notificações em tempo real
- Rate limiting
- Soft delete
- Auditoria completa
- Logs estruturados
- Monitoring básico

---

## Avaliação de Bônus

**Pontuação extra:** até +30 pontos
- Funcionalidades Avançadas: +1 ponto cada
- Técnicas Avançadas: +2 pontos cada

**Exemplo:**
- Requisitos Mínimos = 70 (funcional) + 20 (técnico) + 10 (documentação) = **100 pontos**
- Bônus Implementados = +15 (funcionalidades) + 10 (técnicas) = **+25 pontos**
- **Total:** 125 pontos (excelente para júnior com aspirações de pleno)

---

## Suporte

Durante o desenvolvimento, você pode:
- Consultar a documentação dos frameworks
- Usar Stack Overflow para dúvidas técnicas
- Implementar bibliotecas básicas se necessário
- Utilizar ferramentas de IA para acelerar o desenvolvimento, desde que consiga explicar tecnicamente a implementação

---

**Boa sorte!**
