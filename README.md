# Copa de Software

Plataforma de competição de programação utilizada na **I Copa de Software da UEPA**, reunindo portal público, arena de submissão em tempo real, painel administrativo, orquestração de torneios e motor isolado de julgamento multi-linguagem.

### Arquitetura

O sistema é dividido em cinco repositórios especializados, reunidos neste repositório principal via **Git Submodules** e executados localmente via **Docker Compose**:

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

### Módulos e repositórios

| Camada | Diretório | Repositório | Papel |
| :--- | :--- | :--- | :--- |
| **Portal & Admin** | `./` (raiz) | [Copa-de-Software](https://github.com/LeonanFr/Copa-de-Software) | Portal público, regulamentos, inscrições, painel administrativo e placar ao vivo. |
| **Arena do Competidor** | `services/arena-client` | [Algoritmos](https://github.com/LeonanFr/Algoritmos) | Ambiente de competição e sala de prática com editor de código integrado. |
| **API Core** | `services/api-core` | [Copa-de-Software-Api](https://github.com/LeonanFr/Copa-de-Software-Api) | Autenticação, check-in, sorteio automático de equipes, reservas e transmissão do ranking via SSE. |
| **Orquestrador** | `services/orchestrator` | [OrquestradorAlgoritmos](https://github.com/LeonanFr/OrquestradorAlgoritmos) | Controle de submissões, regras de cooldown, despacho para o executor e sincronização via WebSockets. |
| **Online Judge** | `services/judge-executor` | [AlgoritmosemRevezamento](https://github.com/LeonanFr/AlgoritmosemRevezamento) | Execução isolada em container (`C`, `C++`, `Java`, `Kotlin`, `Python`, `JS`) com pool de JVMs pré-aquecidas e teste de estresse. |

### Funcionamento técnico

- **Pool de JVMs pré-aquecidas (`jvmpool.go` / `prewarm.go`):** submissões em Java e Kotlin têm custo alto de inicialização a frio. O executor mantém processos JVM já inicializados (`Worker.java`) prontos para avaliar o código enviado.
- **Comunicação em tempo real:** o placar público utiliza **Server-Sent Events (SSE)** para difusão unidirecional a partir da API Core, enquanto a arena utiliza **WebSockets** bidirecionais no Orquestrador para retorno de julgamento e estado das partidas.
- **Separação entre portal e julgamento:** isolar a API administrativa do orquestrador de submissões evita que picos de envio de código afetem o portal de inscrições e o placar do evento.

### Execução local (Docker Compose)

#### 1. Clonar o repositório com os submódulos

```bash
git clone --recurse-submodules [https://github.com/LeonanFr/Copa-de-Software.git](https://github.com/LeonanFr/Copa-de-Software.git)
cd Copa-de-Software
```

Caso já tenha clonado sem os submódulos:

```bash
git submodule update --init --recursive
```

#### 2. Subir os serviços

```bash
docker compose up --build
```

Após a inicialização dos containers, os serviços estarão disponíveis localmente em:
- **Portal & Painel Admin:** `http://localhost:3000`
- **Arena de Competição:** `http://localhost:3001`
- **API Core:** `http://localhost:8080`
- **Orquestrador:** `http://localhost:8081`
- **Online Judge (Executor):** `http://localhost:8082`