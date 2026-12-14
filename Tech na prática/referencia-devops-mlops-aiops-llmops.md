# Tech na prática

> **Fonte:** artigo de Dennis Rojas, publicado na newsletter *Tech na Prática* (LinkedIn Pulse, 13/12/2026).
> Link original: https://www.linkedin.com/pulse/devops-mlops-aiops-e-llmops-como-essas-disciplinas-coexistem-rojas-u2ref/
>
> **Nota:** este arquivo é um **resumo estruturado** do artigo, com a mesma organização de seções e os pontos principais, reescritos com as próprias palavras. As figuras foram baixadas e estão na pasta `images/`, na ordem em que aparecem no artigo. Como o texto não é cópia integral, consulte a fonte original para a versão completa.

**Hashtags do artigo:** #TechNaPratica #FintechDev #TechPix #DevOps #MLOps #AIOps #LLMOps #AIEngineering #SoftwareArchitecture #SystemDesign #EngenhariaDeSoftware #InteligenciaArtificial

https://www.linkedin.com/pulse/devops-mlops-aiops-e-llmops-como-essas-disciplinas-coexistem-rojas-u2ref/

DevOps, MLOps, AIOps e LLMOps: como essas disciplinas coexistem em uma fintech?
Dennis Rojas
Staff Software Engineer | Distributed Systems | High-Scale Platforms

December 13, 2026
---

## Figura de capa

![Capa do artigo: DevOps, MLOps, AIOps e LLMOps em uma fintech](images/capa.png)

---

## Introdução

O artigo usa um estudo de caso fictício, a fintech **TechPix**, para comparar quatro disciplinas: **DevOps**, **MLOps**, **AIOps** e **LLMOps**. O caso é usado no curso *FintechDev* do Tech na Prática.

### Conhecendo a TechPix

A TechPix é uma instituição financeira digital que oferece:

- transferências Pix;
- contas digitais;
- gestão de saldo;
- serviços de pagamento.

Os desafios de engenharia listados são de escala, confiabilidade, prevenção a fraude e atendimento ao cliente.

**Figura 1 — Volumes de referência da TechPix (tabela):** resume o porte do sistema: milhões de clientes cadastrados e ativos por dia, dezenas de milhões de transações diárias, pico de 5.000 TPS, disponibilidade esperada de 99,99% e cerca de 100 mil interações/dia com o atendimento por IA.

![Figura 1 — Volumes de referência da TechPix](images/fig-01.png)

---

## 1. DevOps: o ciclo de vida do software

Exemplo: uma nova funcionalidade de **agendamento de transferências Pix**, que toca seis componentes do sistema.

**Ideia central:** build, validação e deploy automatizados, com liberação gradual (*canary release* de 5% do tráfego).

**Figura 2 — Fluxo de entrega contínua:** o desenvolvedor envia o código ao repositório, que dispara o pipeline de CI com testes automatizados e análise de segurança. O artefato é publicado em um registro de contêineres e implantado pelo Argo CD no Kubernetes, com observabilidade ativa. Uma decisão verifica se os SLOs estão atendidos: se sim, o rollout continua; se não, o rollout é interrompido ou revertido.

![Figura 2 — Fluxo de entrega contínua](images/fig-02.png)

**Ferramentas citadas:** GitHub Actions, Tekton, Docker, Kubernetes, Terraform, Argo CD, Prometheus, Grafana.

**Métricas de referência (DORA e operação):**

- frequência de deploy;
- lead time de mudança;
- taxa de falha em mudanças;
- tempo de recuperação;
- disponibilidade e latência.

---

## 2. MLOps: o ciclo de vida dos modelos de Machine Learning

Exemplo: um **modelo antifraude** que substitui regras determinísticas.

**Pontos principais:**

- engenharia e gestão de *features*;
- **data drift** (mudança na distribuição dos dados de entrada) e **concept drift** (mudança na relação entre entrada e resultado), ilustrados com um exemplo de Black Friday;
- retreino e monitoramento contínuo do modelo.

**Figura 3 — Ciclo de vida do modelo:** o histórico de transações alimenta um data lake, passa por validação e engenharia de features e chega a uma feature store. O modelo é treinado e avaliado; se não for aprovado, volta à engenharia de features. Se aprovado, é registrado, exposto por uma API de inferência e monitorado quanto a drift. Uma avaliação de retreinamento pode reiniciar o ciclo.

![Figura 3 — Ciclo de vida do modelo](images/fig-03.png)

**Ferramentas citadas:** Python, MLflow, Apache Airflow, Feast, Kubeflow, KServe, Evidently.

**Métricas de referência:** precisão e recall, falsos positivos e falsos negativos, PR-AUC, drift, latência de inferência e perda por fraude.

**Figura 4 — Fluxo de uma transferência com antifraude (diagrama de sequência):** o app pede a transferência ao serviço de pagamentos, que solicita a análise de risco ao antifraude. Este executa a inferência no modelo de ML e devolve um score. Com risco aceitável, a movimentação é registrada no ledger e a transferência é concluída. Com risco elevado, o app recebe um pedido de validação adicional.

![Figura 4 — Fluxo de transferência com antifraude](images/fig-04.png)

---

## 3. AIOps: inteligência artificial aplicada à operação

Exemplo: um **incidente de latência em uma sexta-feira à noite**, com seis alertas correlacionados.

**Figura 5 — Linha do tempo do incidente (tabela):** sequência de eventos ao longo da noite: deploy do serviço de pagamentos, aumento no tempo de consultas SQL, saturação do pool de conexões, aumento da latência das APIs, crescimento dos timeouts e, por fim, aumento de erros nas transferências.

![Figura 5 — Linha do tempo do incidente](images/fig-05.png)

**Hipótese levantada:** a degradação começou após o último deploy. A investigação aponta para tempos de consulta no PostgreSQL e saturação do pool de conexões.

**Figura 6 — Fluxo de resposta a incidentes:** logs, métricas, traces e eventos de deployment alimentam uma plataforma de observabilidade. Em seguida, vêm detecção de anomalias, correlação de eventos e uma hipótese de causa raiz. Se existe ação segura e autorizada, executa-se o runbook; caso contrário, aciona-se a engenharia. Depois, valida-se a recuperação e registra-se o post-mortem.

![Figura 6 — Fluxo de resposta a incidentes](images/fig-06.png)

**Ações que podem ser automatizadas:**

1. interromper o rollout;
2. fazer rollback;
3. abrir o incidente;
4. acionar o time responsável;
5. executar o runbook.

**Ferramentas citadas:** Dynatrace, Grafana, OpenTelemetry, Prometheus, Elastic, Datadog, PagerDuty.

**Métricas de referência:** MTTD (tempo médio para detectar), MTTR (tempo médio para recuperar), taxa de alertas falsos, acurácia de correlação e taxa de sucesso de remediação.

---

## 4. LLMOps: o ciclo de vida das aplicações de IA generativa

Exemplo: um **assistente de atendimento** que responde à pergunta do cliente: *"Por que meu Pix foi recusado?"*

O assistente precisa consultar dados reais da transação. Por isso, o artigo mostra uma resposta de API em JSON, com status `REJECTED`, motivo `DAILY_LIMIT_EXCEEDED`, valor de R$ 1.500,00 e limite disponível de R$ 800,00. A resposta gerada explica o motivo ao cliente com base nesses dados.

```json
{
  "status": "REJECTED",
  "reason": "DAILY_LIMIT_EXCEEDED",
  "amount": 1500.00,
  "availableLimit": 800.00
}
```

**Figura 7 — Arquitetura do assistente de IA:** o app passa pelo API Gateway e pela autenticação até o orquestrador de IA. Guardrails de entrada filtram a requisição, e a intenção do cliente define o caminho: dúvidas institucionais vão para RAG com banco vetorial; dados transacionais vão para ferramentas autorizadas que chamam APIs de negócio. O contexto montado alimenta o LLM, cuja saída passa por guardrails antes de chegar ao cliente, com observabilidade e evals em paralelo.

![Figura 7 — Arquitetura do assistente de IA](images/fig-07.png)

**Figura 8 — Dimensões de avaliação (tabela):** cada avaliação verifica um aspecto da resposta: se está fundamentada no contexto, se é relevante, se a ferramenta certa foi usada, se as permissões foram respeitadas, se há alucinação, além de latência e custo por interação.

![Figura 8 — Dimensões de avaliação](images/fig-08.png)

**Pontos principais:**

- **Evals:** avaliação sistemática das respostas do modelo;
- **Pipeline de LLMOps:** versionamento de prompts, avaliação, observabilidade e controle de custo.

**Figura 9 — Pipeline de LLMOps:** uma alteração de prompt ou modelo é versionada e testada em um dataset de avaliação, com execução de evals, testes de segurança e comparação com um baseline. Se os critérios forem atendidos, segue-se para deploy gradual, monitoramento em produção e coleta de feedback. Se não, a alteração volta para revisão. Novos casos de avaliação são incorporados ao dataset.

![Figura 9 — Pipeline de LLMOps](images/fig-09.png)

**Ferramentas citadas:** Langfuse, LangWatch, OpenTelemetry, LangGraph, Ragas, pgvector, Amazon Bedrock e APIs de provedores de LLM.

**Métricas de referência:** taxa de alucinação, custo por interação, uso de tokens, TTFT (tempo até o primeiro token), qualidade da resposta, taxa de resolução e precisão na escolha de ferramentas.

---

## 5. Como essas quatro disciplinas coexistem?

O artigo mostra que as disciplinas se sobrepõem em ferramentas (como OpenTelemetry e Prometheus), mas cada uma responde a uma pergunta diferente. Elas formam camadas de um mesmo sistema.

**Figura 10 — Arquitetura integrada da TechPix:** o cliente acessa o aplicativo e o API Gateway, que atendem os serviços financeiros (pagamentos, ledger, Kafka e contas). Em volta deles, ficam as camadas de cada disciplina: DevOps com CI/CD e Kubernetes/IaC, LLMOps com o orquestrador de IA, RAG, ferramentas, LLM e guardrails, MLOps com treinamento, model registry, feature store e o modelo antifraude, e AIOps com telemetria, detecção de anomalias e correlação/remediação. Linhas tracejadas indicam a atuação de cada camada sobre as demais.

![Figura 10 — Arquitetura integrada da TechPix](images/fig-10.png)

## 6. Qual é a diferença entre elas?

- **DevOps** trata do ciclo de vida do software.
- **MLOps** trata do ciclo de vida dos modelos de Machine Learning.
- **AIOps** usa IA para operar sistemas. Pode depender de MLOps ou LLMOps para os próprios componentes.
- **LLMOps** trata do ciclo de vida de aplicações de IA generativa.

**Figura 11 — Comparação entre as disciplinas (tabela):** compara foco, principal ativo, versionamento, forma de validação, risco típico e um exemplo na TechPix para cada disciplina. Por exemplo, o risco típico é regressão no DevOps, drift no MLOps, falsos alertas no AIOps e alucinação no LLMOps.

![Figura 11 — Comparação entre as disciplinas](images/fig-11.png)

## 7. Uma única transferência Pix envolvendo as quatro disciplinas

O artigo acompanha uma transferência Pix de R$ 2.000,00 e mostra o papel de cada disciplina na mesma operação:

- **DevOps:** o código que processa a transferência chega à produção com deploy automatizado e rollback disponível.
- **MLOps:** o modelo antifraude avalia a transação em tempo real.
- **AIOps:** se a latência subir, a correlação de alertas identifica a causa provável.
- **LLMOps:** se o cliente perguntar sobre a transação, o assistente responde com base nos dados reais.

---

## Conclusão

Os fundamentos compartilhados entre as quatro disciplinas são:

- automação;
- observabilidade;
- versionamento;
- segurança;
- governança;
- experimentação;
- melhoria contínua.

O artigo fecha com uma chamada para o curso de engenharia de software do Tech na Prática: https://technapratica.com.br
