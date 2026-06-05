# Desafio Técnico — Plataforma de Atendimento Omnichannel

Solução para o desafio técnico de Dev Sênior da Nectar. O projeto é uma plataforma de atendimento omnichannel composta por um **backend** (API REST em Java/Spring Boot) e um **frontend** (caixa de entrada do atendente em Vue 3).

O desafio tem duas frentes:
1. **Frontend** — construir a interface do atendente consumindo a API existente
2. **Backend** — identificar e corrigir 6 bugs plantados no código

---

## Clonando o repositório

Este repositório utiliza **git submodules** para o backend e o frontend. Clone com a flag `--recurse-submodules` para baixar tudo de uma vez:

```bash
git clone --recurse-submodules https://github.com/queirozgabriel1498/desafio-tecnico-nectar.git
cd desafio-tecnico-nectar
```

Se já clonou sem a flag, inicialize os submodules manualmente:

```bash
git submodule update --init --recursive
```

---

## Como rodar

### Pré-requisitos

- Java 17+
- Maven 3.9+
- Node.js 18+
- npm 9+

### 1. Backend

```bash
cd omni-challenge-backend
mvn spring-boot:run
```

API disponível em `http://localhost:8080`. Banco H2 em memória, recriado a cada boot com dados de exemplo.

Console H2: `http://localhost:8080/h2-console` (JDBC URL `jdbc:h2:mem:omni`, user `sa`, sem senha).

### 2. Frontend

```bash
cd omni-challenge-frontend
npm install
npm run dev
```

App disponível em `http://localhost:5173`.

> **Importante:** o backend precisa estar rodando antes de abrir o frontend.

---

## Backend — `omni-challenge-backend`

API REST que simula a infraestrutura de uma plataforma de atendimento. Mensagens chegam por webhook, são agrupadas em conversas e o atendente responde.

### Stack

- Java 17 · Spring Boot 3.2.5 · Spring Data JPA · H2

### Endpoints

| Método | Rota | Descrição |
|---|---|---|
| `GET` | `/api/conversations` | Lista conversas com prévia e não-lidas |
| `GET` | `/api/conversations/{id}/messages` | Mensagens da conversa (zera não-lidas) |
| `POST` | `/api/conversations/{id}/messages` | Envia resposta do atendente |
| `POST` | `/api/webhooks/inbound` | Simula mensagem recebida (para testes) |

### Estrutura

```
OmniApplication.java   — main, CORS e seed de dados
Model.java             — entidades (Conversation, Message) e enums
Repositories.java      — repositórios Spring Data
Dtos.java              — DTOs de entrada/saída
InboxService.java      — regras de negócio + ProviderClient mock
InboxController.java   — endpoints REST
```

### Bugs corrigidos

Foram identificados e corrigidos 6 bugs no código herdado. A documentação detalhada de cada um (sintoma → causa raiz → correção → justificativa) está em [`omni-challenge-backend/BUGS.md`](omni-challenge-backend/BUGS.md).

---

## Frontend — `omni-challenge-frontend`

Caixa de entrada do atendente (inbox) construída em Vue 3 + TypeScript. Consome a API REST do backend.

### Stack

- Vue 3 (Composition API) · TypeScript · Vite · Pinia

### Funcionalidades

- **Lista de conversas** — sidebar com nome, canal (WhatsApp/Instagram), prévia, não-lidas e timestamp
- **Thread de mensagens** — bolhas inbound/outbound com horário
- **Envio de resposta** — Enter envia, Shift+Enter quebra linha
- **Status de entrega** — enviando → enviada → falhou
- **Atualização em tempo real** — polling automático (conversas 5s, mensagens 1.5s)
- **Responsividade** — sidebar/thread alternados em mobile

### Arquitetura

```
src/
├── api/           — cliente HTTP tipado (fetch nativo)
├── composables/   — lógica reutilizável (polling)
├── stores/        — Pinia store centralizada
├── types/         — enums e interfaces (espelho do backend)
├── components/
│   ├── inbox/     — componentes de domínio
│   └── ui/        — componentes genéricos
├── App.vue        — layout principal
└── main.ts        — bootstrap
```

### Decisões técnicas

As decisões de arquitetura e implementação estão documentadas em [`omni-challenge-frontend/decisoes-tecnicas.md`](omni-challenge-frontend/decisoes-tecnicas.md). Destaques:

- **Polling** ao invés de SSE/WebSocket — backend é REST puro, sem suporte a push
- **Pinia** para estado — oficial do Vue 3, tipagem nativa
- **fetch nativo** — sem axios, wrapper tipado é suficiente para 3 endpoints
- **Ordenação client-side** — mensagens ordenadas por `sentAt`, defesa contra inconsistência do backend
- **CSS vanilla** — design tokens via custom properties, sem framework CSS

---

## Testar recebimento de mensagem

Com ambos os projetos rodando, simule uma mensagem inbound via webhook:

```bash
curl -X POST http://localhost:8080/api/webhooks/inbound \
  -H "Content-Type: application/json" \
  -d '{
    "provider": "zap",
    "externalId": "evt-test",
    "channelAccount": "loja-oficial",
    "contactIdentity": "+5511999998888",
    "contactName": "Maria Souza",
    "text": "Mensagem de teste",
    "sentAt": "2026-06-05T12:00:00Z"
  }'
```

A mensagem aparece na interface em até 1.5 segundos.

---

## Build de produção

```bash
# Frontend
cd omni-challenge-frontend
npm run build     # type-check + build
npm run preview   # serve o build local

# Backend
cd omni-challenge-backend
mvn package       # gera o .jar
```
