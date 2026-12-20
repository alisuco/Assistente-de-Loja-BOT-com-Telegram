# Arquitetura de Chatbot para Telegram com n8n, PostgreSQL e Ngrok

Este projeto implementa uma infraestrutura orientada a eventos para automação de atendimento via chatbot no Telegram. A solução utiliza o n8n como motor de orquestração de fluxos, PostgreSQL para persistência transacional de dados e ngrok para gerenciamento de túneis seguros de borda, permitindo a recepção de webhooks em ambiente de desenvolvimento local.

---

## 1. Visão Geral da Arquitetura

O sistema é composto por três serviços orquestrados via Docker Compose, isolados em uma rede interna e com volumes persistentes para garantir a integridade dos dados e das execuções.

```mermaid
graph TD
    A[Telegram Client] -->|HTTPS Webhook| B(Ngrok Edge Proxy)
    B -->|Encaminha Requisição| C[n8n Workflow Engine]
    C -->|Persiste Estado / Histórico| D[(PostgreSQL Database)]

    subgraph Docker Network
        C
        D
    end
```

### Componentes do Sistema

* **n8n (Motor de Processamento):** Responsável por interpretar as requisições HTTP oriundas do Telegram, executar regras de negócio condicionais, integrar APIs externas e retornar as respostas ao usuário.
* **PostgreSQL (Camada de Persistência):** Utilizado pelo n8n em substituição ao SQLite padrão. Garante maior concorrência, estabilidade e consistência relacional para o armazenamento de workflows, credenciais, histórico de execuções e dados de estado.
* **ngrok (Gateway de Túnel):** Fornece um endpoint público HTTPS estático mapeado para a porta interna do n8n, permitindo que os servidores do Telegram entreguem webhooks de forma síncrona para a aplicação local.

---

## 2. Estrutura do Repositório

```text
├── .env                  # Variáveis de ambiente sensíveis e de configuração (ignorado pelo git)
├── .env.example          # Template padronizado de variáveis de ambiente
├── .gitignore            # Diretrizes de exclusão para controle de versão
├── docker-compose.yml    # Manifesto de declaração e orquestração de containers
├── README.md             # Documentação técnica do projeto
├── workflows/            # Exportações dos fluxos JSON prontos para importação no n8n
└── nodes/                # Módulo para extensões e customizações de nós do n8n
```

---

## 3. Workflows Disponíveis

Os fluxos que compõem a lógica de atendimento e agendamento da clínica estão salvos no diretório `workflows/` e podem ser importados diretamente para qualquer instância do n8n:

1. **`Bot projeto IA.json`**: Cérebro principal do chatbot (IA Agent, integração com Gemini, memória Postgres e ferramentas de consulta/agendamento/cancelamento).
2. **`Pré-agendamento.json`**: Subfluxo responsável por registrar a pré-reserva na planilha com status PENDENTE e notificar o gerente via Telegram com botões de aprovação.
3. **`Confirmacao de Agendamento.json`**: Subfluxo acionado pelas ações do gerente, atualizando o status na planilha (CONFIRMADO/RECUSADO/CANCELADO) e notificando o cliente.
4. **`Lembrete de Agendamentos`**: Rotina automatizada disparada diariamente para envio de lembretes aos clientes com agendamentos confirmados para hoje e amanhã.

---

## 4. Guia Rápido: Importação dos Workflows para Instâncias Existentes

Caso você já possua um ambiente n8n rodando (seja via Docker, Cloud ou Desktop) e deseje apenas importar e utilizar a inteligência deste chatbot, siga o procedimento abaixo:

### Passo 1: Obtenção dos JSONs
Baixe ou clone este repositório e navegue até a pasta **`workflows/`**.

### Passo 2: Importação no Painel do n8n
1. Acesse o painel do n8n.
2. No menu lateral, acesse **Workflows**.
3. No canto superior direito, clique em **`Import from File`** e selecione os arquivos JSON um a um.

### Passo 3: Configuração de Credenciais e IDs
1. **Credenciais:** Configure suas credenciais de **Telegram API** e **Google Sheets OAuth2 API**.
2. **Planilha Google Sheets:** Atualize os nós de planilha para apontar para a sua própria planilha e abas (`clinica` e `agendamentos`).
3. **IDs de Workflows:** Garanta que o fluxo principalponte para o ID correto do subfluxo de pré-agendamento em sua instância.

---

## 5. Especificação Técnica das Variáveis de Ambiente

As configurações sensíveis são injetadas no tempo de execução através de um arquivo `.env`. Abaixo está a descrição de cada parâmetro utilizado no manifesto:

| Variável | Descrição | Exemplo |
| :--- | :--- | :--- |
| `NGROK_AUTHTOKEN` | Token de autenticação fornecido pelo painel do ngrok. | `2abcXyZ...token_exemplo...` |
| `NGROK_DOMAIN` | Domínio estático reservado para o túnel HTTPS. | `app.ngrok-free.dev` |
| `POSTGRES_USER` | Usuário administrador da instância do PostgreSQL. | `n8n_user` |
| `POSTGRES_PASSWORD` | Senha de acesso para o banco de dados relacional. | `senha_complexa` |
| `POSTGRES_DB` | Nome do database dedicado ao armazenamento do n8n. | `n8n_memory` |

---

## 6. Guia de Instalação e Execução (Stack Completa)

### 6.1. Pré-requisitos de Infraestrutura
* Docker Engine (versão 20.10 ou superior)
* Docker Compose (versão 2.0 ou superior)

### 6.2. Procedimento de Deploy Local

1. **Clonagem e Configuração do Ambiente:**
   Copie o template de variáveis e ajuste com seus parâmetros privados:
   ```bash
   cp .env.example .env
   ```
   Edite o arquivo `.env` preenchendo as chaves de acesso do ngrok e as credenciais do banco de dados.

2. **Inicialização dos Serviços:**
   Suba a stack em segundo plano utilizando o Docker Compose:
   ```bash
   docker compose up -d
   ```

3. **Validação de Saúde dos Serviços:**
   Certifique-se de que os containers estão em execução contínua:
   ```bash
   docker compose ps
   ```

4. **Acesso à Interface de Administração:**
   Abra o navegador e acesse a URL configurada ou `http://localhost:5678`.

---

## 7. Procedimentos de Manutenção e Operações (Runbook)

### Recuperação de Acesso Administrativo
Em caso de perda de credenciais de login no painel do n8n, utilize a interface de linha de comando integrada ao container para redefinir o acesso sem comprometer os fluxos armazenados no banco de dados:

```bash
docker exec -it n8n n8n user-management:reset
```

### Persistência e Volumes
Os dados de execução e o estado do banco relacional são mantidos em volumes dedicados do Docker (`n8n_data` e `postgres_data`), assegurando que atualizações de imagem ou reinicializações de container não causem perda de dados ou degradação dos fluxos do bot do Telegram.

---

## 8. Autor

Desenvolvido por **Alison**.

<p align="left">
  <img src="https://github.com/alisuco.png" width="80px" alt="Avatar do Autor" style="border-radius: 50%;"/>
</p>
