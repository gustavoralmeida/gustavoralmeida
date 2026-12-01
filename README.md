<h1 align="center">Gustavo Almeida</h1>

<p align="center">
  <strong>Desenvolvedor Backend</strong> · Java · Spring Boot · React<br>
  <sub>Sistemas de alto volume para varejo farmacêutico e engenharia de agentes de IA</sub>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white" alt="Java">
  <img src="https://img.shields.io/badge/Spring_Boot-6DB33F?style=for-the-badge&logo=springboot&logoColor=white" alt="Spring Boot">
  <img src="https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB" alt="React">
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript">
  <img src="https://img.shields.io/badge/MongoDB-47A248?style=for-the-badge&logo=mongodb&logoColor=white" alt="MongoDB">
  <img src="https://img.shields.io/badge/Apache_Kafka-231F20?style=for-the-badge&logo=apachekafka&logoColor=white" alt="Kafka">
  <img src="https://img.shields.io/badge/Kubernetes-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white" alt="Kubernetes">
  <img src="https://img.shields.io/badge/Datadog-632CA6?style=for-the-badge&logo=datadog&logoColor=white" alt="Datadog">
  <img src="https://img.shields.io/badge/Claude_Code-D97757?style=for-the-badge&logo=anthropic&logoColor=white" alt="Claude Code">
  <img src="https://img.shields.io/badge/MCP-000000?style=for-the-badge&logo=modelcontextprotocol&logoColor=white" alt="MCP">
</p>

---

## Engenharia de backend

Atuo em varejo farmacêutico, onde a lentidão de uma requisição vira fila no caixa da loja. É um contexto de alto volume e baixa tolerância a falha, e ele define as decisões abaixo.

**Arquitetura BFF em Java e Spring Boot.** Projeto e opero camadas *backend for frontend* sobre WebFlux: composição reativa de vários serviços internos numa resposta única, contrato estável para o front e tratamento de exceção centralizado em biblioteca compartilhada entre os BFFs.

**Resiliência em integração com terceiro.** Domínio das falhas que não são minhas: timeout, fallback e, sobretudo, visibilidade. O trabalho concreto é impedir que a indisponibilidade de um parceiro chegue ao operador como tela vazia sem explicação, e que ela apareça no painel antes de aparecer no chamado.

**Dado em movimento.** MongoDB e Kafka no fluxo transacional; captura de mudança (CDC) de PostgreSQL para Oracle no fluxo analítico, com transformação declarativa entre as pontas.

**Diagnóstico antes de correção.** Uso Datadog para converter "está lento" em um número com dono e ordem de grandeza. Mudança sem medição anterior é aposta, e aposta em produção de varejo custa venda perdida.

## Engenharia de agentes de IA

Domínio do ciclo completo de um agente em operação real: conhecimento, contexto, execução, memória e contenção. A plataforma descrita abaixo é minha, roda local e sustenta o meu próprio fluxo de engenharia, do primeiro prompt ao deploy.

| Camada | Mecanismo que eu construí | O que ela garante |
|---|---|---|
| **Conhecimento** | Arquitetura **RAG** sobre vault Obsidian versionado, com recuperação obrigatória antes de qualquer tarefa | O agente parte do que já foi aprendido, e a nota é reconciliada quando o código em produção a contradiz |
| **Contexto** | Hooks de `SessionStart` | Regra do time, etapa da demanda e memória relevante entram antes do primeiro token |
| **Execução** | Hooks de `PreToolUse` | Comando destrutivo é interceptado antes de rodar: contenção projetada para a falha do agente, não confiança nele |
| **Registro** | Hooks de `PostToolUse` | O que foi descoberto volta para a base de conhecimento sem depender de alguém lembrar |
| **Memória** | Servidor **MCP** local sobre o histórico bruto das sessões | O comando exato e o erro literal que a compactação de contexto descarta seguem recuperáveis sob consulta |
| **Processo** | Esteira de demandas com uma sessão isolada por etapa | Nada avança de etapa sem critério de saída conferido contra o GitLab |
| **Observabilidade** | Painel operacional em Node sobre os transcripts | Estado de cada demanda do dia visível sem precisar abrir conversa |

Nada disso é configuração improvisada: é software com teste e medição, com **65 casos de teste** automatizados e leitura incremental de **368 MB de transcript em 31 ms** após o primeiro carregamento.

## Stack

| | |
|---|---|
| **Backend** | Java · Spring Boot · WebFlux · Node.js · PHP |
| **Front** | React · TypeScript · Vite · MobX |
| **Dados** | MongoDB · PostgreSQL · Oracle · Kafka · Debezium |
| **Infra** | Docker · Kubernetes (EKS) · GitLab CI · Datadog |
| **IA / Agentes** | Claude Code · MCP · RAG · Obsidian · design de hooks e skills |
| **Qualidade** | JUnit · JaCoCo · SonarQube · teste de integração |

## Como eu trabalho

**Evidência antes de opinião.** Afirmação forte sobre causa vem com a medição ao lado, ou sai marcada como hipótese.

**Code review é conversa técnica, não carimbo.** Explico o porquê de cada apontamento e espero o mesmo de quem me revisa.

**Produção com rede de proteção.** Janela acordada, evidência de teste e plano de retorno. Em sistema de loja, o custo de um rollback improvisado é o balcão parado.

**O que eu repito, eu automatizo.** Terceira vez na mão é sinal de que faltou ferramenta.

---

<h3 align="center">Vamos conversar</h3>

<p align="center">
  Aberto a oportunidades de backend pleno ou sênior, presencial em Paracatu-MG ou remoto.
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/gustavorodrigues-almeida">
    <img src="https://img.shields.io/badge/LinkedIn-Gustavo_Rodrigues_Almeida-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn">
  </a>
</p>

<p align="center">
  <sub>A maior parte do meu código do dia a dia vive em repositórios privados de cliente.<br>
  O gráfico aqui registra a atividade; o conteúdo, por contrato, não dá para abrir.</sub>
</p>
