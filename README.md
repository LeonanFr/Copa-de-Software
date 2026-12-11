# Copa de Software — Ecossistema Distribuído

Plataforma completa de competição de programação utilizada na **I Copa de Software da UEPA**, integrando portal público, arena de submissão em tempo real, gestão administrativa, orquestração de torneios e motor isolado de julgamento multi-linguagem.

---

### Arquitetura do Ecossistema

O sistema é dividido em cinco repositórios especializados, consolidados neste repositório Hub via **Git Submodules** e orquestrados localmente via **Docker Compose**:

```text
┌───────────────────────────┐       ┌───────────────────────────┐
│   Portal & Admin (Web)    │       │  Arena & Editor (Web)     │
│   Copa-de-Software (raiz) │       │  services/arena-client    │
└─────────────┬─────────────┘       └─────────────┬─────────────┘
              │ REST / SSE                        │ REST / WebSockets
              ▼                                   ▼
┌───────────────────────────┐       ┌───────────────────────────┐
│      API Core (Go)        │       │    Orquestrador (Go)      │
│    services/api-core      │       │  services/orchestrator    │
│  Inscrições, Sorteio, SSE │       │  Filas, Cooldown, Arena   │
└─────────────┬─────────────┘       └──────┬──────────────┬─────┘
              │                            │              │ HTTP
              ▼                            ▼              ▼
       ┌────────────────────────────────────┐   ┌───────────────────────────┐
       │             MongoDB                │   │   Online Judge (Go/Java)  │
       │  Equipes, Submissões e Ranking     │   │  services/judge-executor  │
       └────────────────────────────────────┘   │  Sandbox + JVM Pre-warm   │
                                                └───────────────────────────┘
```

### Módulos e Repositórios Integrados

| Camada | Diretório no Hub | Repositório Original | Responsabilidade Técnica |
| :--- | :--- | :--- | :--- |
| **Portal & Admin** | `./` (raiz) | [Copa-de-Software](https://github.com/LeonanFr/Copa-de-Software) | Portal público, regulamentos, inscrições, painel administrativo e visualização do placar ao vivo. |
| **Arena do Competidor** | `services/arena-client` | [Algoritmos](https://github.com/LeonanFr/Algoritmos) | Ambiente de competição e sala de prática com editor de código integrado. |
| **API Core** | `services/api-core` | [Copa-de-Software-Api](https://github.com/LeonanFr/Copa-de-Software-Api) | Autenticação, check-in, sorteio automático de equipes, reservas e transmissão do ranking via **SSE**. |
| **Orquestrador** | `services/orchestrator` | [OrquestradorAlgoritmos](https://github.com/LeonanFr/OrquestradorAlgoritmos) | Controle de submissões, regras de cooldown, despacho para o executor e sincronização via **WebSockets**. |
| **Online Judge** | `services/judge-executor` | [AlgoritmosemRevezamento](https://github.com/LeonanFr/AlgoritmosemRevezamento) | Execução isolada em container (`C`, `C++`, `Java`, `Kotlin`, `Python`, `JS`) com pool de **JVMs pré-aquecidas** e teste de estresse. |

---

### Decisões de Engenharia

- **Baixa Latência na JVM (`jvmpool.go` / `prewarm.go`):** Submissões em Java e Kotlin sofrem penalidade alta de inicialização a frio (*cold start*). O executor mantém um pool de processos JVM pré-aquecidos (`Worker.java`) prontos para avaliar código em milissegundos.
- **Comunicação Assimétrica em Tempo Real:** O placar público utiliza **Server-Sent Events (SSE)** para difusão unidirecional eficiente, enquanto a arena de competição utiliza **WebSockets** bidirecionais para feedback imediato de julgamento e estado das partidas.
- **Isolamento de Responsabilidades:** A separação entre a API administrativa e o orquestrador de submissões evita que picos de envio de código degradem o portal de inscrições e o placar do evento.

---

### Execução Unificada (Docker Compose)

#### 1. Clonar o Hub com todos os submódulos
```bash
git clone --recurse-submodules [https://github.com/LeonanFr/Copa-de-Software.git](https://github.com/LeonanFr/Copa-de-Software.git)
cd Copa-de-Software
```

*(Caso já tenha clonado anteriormente, inicialize os submódulos com `git submodule update --init --recursive`.)*

#### 2. Subir todo o ecossistema
```bash
docker compose up --build
```

Após a inicialização dos containers, os serviços estarão disponíveis localmente em:
- **Portal & Painel Admin:** `http://localhost:3000`
- **Arena de Competição:** `http://localhost:3001`
- **API Core:** `http://localhost:8080`
- **Orquestrador:** `http://localhost:8081`
- **Online Judge (Executor):** `http://localhost:8082`