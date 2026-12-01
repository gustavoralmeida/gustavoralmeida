<h1 align="center">Gustavo Almeida</h1>

<p align="center">
  <strong>Desenvolvedor Backend</strong> · Java · Spring Boot · React<br>
  <sub>e engenharia de agentes de IA: RAG, MCP, hooks e skills aplicados ao próprio fluxo de trabalho</sub>
</p>

<p align="center">
  Sistemas de varejo farmacêutico: o software do balcão da loja, os BFFs que servem esse balcão<br>
  e as integrações que ligam tudo a parceiros externos.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white" alt="Java">
  <img src="https://img.shields.io/badge/Spring_Boot-6DB33F?style=for-the-badge&logo=springboot&logoColor=white" alt="Spring Boot">
  <img src="https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB" alt="React">
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript">
  <img src="https://img.shields.io/badge/MongoDB-47A248?style=for-the-badge&logo=mongodb&logoColor=white" alt="MongoDB">
  <img src="https://img.shields.io/badge/Kafka-231F20?style=for-the-badge&logo=apachekafka&logoColor=white" alt="Kafka">
  <img src="https://img.shields.io/badge/Kubernetes-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white" alt="Kubernetes">
  <img src="https://img.shields.io/badge/Claude_Code-D97757?style=for-the-badge&logo=anthropic&logoColor=white" alt="Claude Code">
  <img src="https://img.shields.io/badge/MCP-000000?style=for-the-badge&logo=modelcontextprotocol&logoColor=white" alt="MCP">
</p>

---

## O que eu faço

Trabalho num ambiente de **alto volume e baixa tolerância a falha**: quando uma requisição demora, a fila cresce no caixa da farmácia. Isso molda o jeito como eu escrevo código.

- **BFFs em Java / Spring Boot (WebFlux)** — a camada que junta vários serviços internos numa resposta só para o front, com tratamento de erro centralizado e contrato estável.
- **Integração com parceiro externo** — timeout, fallback e, principalmente, observabilidade. Boa parte do meu trabalho é impedir que a falha de um terceiro chegue ao usuário como tela vazia sem explicação.
- **Front em React / Vite / TypeScript** — telas de operação e backoffice, quando o problema está do outro lado da API.
- **Dado em movimento** — MongoDB e Kafka no fluxo transacional; CDC de PostgreSQL para Oracle no fluxo analítico.
- **Medir antes de mexer** — Datadog para transformar "está lento" em um número. Diagnóstico primeiro, correção depois.

## Engenharia de agentes de IA

Além do produto, eu construo o ferramental de IA que o meu próprio trabalho usa. Não é "usar IA no dia a dia": é um ecossistema de agentes com regras, memória persistente e trilhos de segurança.

- **17 skills próprias** para o Claude Code, cada uma com gatilho semântico e template do time: abrir e revisar MR, montar evidência de teste, escrever card, fechar e dar continuidade a sessão longa.
- **Hooks de ciclo de vida** (`SessionStart`, `PreToolUse`, `PostToolUse`) que injetam contexto, avisam quando a sessão fica cara, disparam o registro de conhecimento e **bloqueiam comando git perigoso antes de ele rodar**. Agente com trilho, não agente solto.
- **Servidor MCP de memória** rodando local: grava o histórico bruto de cada sessão e devolve sob consulta o comando exato e o erro literal que a compactação de contexto apagaria.
- **RAG sobre base própria** — um vault Obsidian como fonte de verdade, que o agente é obrigado a consultar *antes* de começar a tarefa e a corrigir quando o código contradiz a nota. Uma página viva por sistema, que cresce a cada descoberta, em vez de dezenas de notas soltas sobre o mesmo assunto.
- **Esteira de demandas**: cada etapa (análise, desenvolvimento, MR, QA, pré-produção, produção) roda numa sessão própria, com critério de saída conferido contra o GitLab antes de avançar.
- **Ferramenta local em Node** que costura tudo: leitura incremental de **368 MB de transcript em 31 ms** depois do primeiro carregamento, **65 casos de teste** e painel web com o estado do dia.

## Stack

| | |
|---|---|
| **Backend** | Java · Spring Boot · WebFlux · Node.js · PHP |
| **Front** | React · TypeScript · Vite · MobX |
| **Dados** | MongoDB · PostgreSQL · Oracle · Kafka · Debezium |
| **Infra** | Docker · Kubernetes (EKS) · GitLab CI · Datadog |
| **IA / Agentes** | Claude Code · MCP · RAG · Obsidian · hooks · skills · design de prompt |
| **Qualidade** | JUnit · JaCoCo · SonarQube · teste de integração |

## Como eu trabalho

- **Evidência antes de opinião.** Se eu afirmo que o gargalo é X, tem medição junto.
- **Code review é conversa técnica**, não carimbo. Eu explico o porquê e aceito que me expliquem.
- **Mudança em produção** com janela, evidência de teste e plano de volta. Sem surpresa para quem está no balcão.
- **Automatizo o que eu repito.** Se fiz três vezes na mão, vira skill, hook ou script.

---

<p align="center">
  <sub>A maior parte do meu código do dia a dia vive em repositórios privados de cliente.<br>
  O gráfico aqui mostra a atividade; o conteúdo, infelizmente, não dá para abrir.</sub>
</p>
