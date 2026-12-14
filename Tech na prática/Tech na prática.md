# Tech na prática

https://www.linkedin.com/pulse/devops-mlops-aiops-e-llmops-como-essas-disciplinas-coexistem-rojas-u2ref/

DevOps, MLOps, AIOps e LLMOps: como essas disciplinas coexistem em uma fintech?
Dennis Rojas
Dennis Rojas
Staff Software Engineer | Distributed Systems | High-Scale Platforms


December 13, 2026
Imagine uma fintech que processa milhões de transações financeiras diariamente, precisa identificar fraudes em tempo real, garantir alta disponibilidade e oferecer atendimento inteligente aos seus clientes.

Essa empresa precisa desenvolver software, operar infraestrutura, manter modelos de Machine Learning e garantir que suas aplicações de inteligência artificial generativa sejam confiáveis.

É nesse cenário que encontramos quatro disciplinas cada vez mais presentes na engenharia moderna: DevOps, MLOps, AIOps e LLMOps.

Para entender como cada uma funciona, vamos conhecer a TechPix, uma fintech fictícia que utilizamos como estudo de caso na formação FintechDev, da Tech na Prática.

Conhecendo a TechPix
A TechPix é uma instituição financeira digital que oferece transferências Pix, contas digitais, gerenciamento de saldos e serviços de pagamento.

Para este estudo, vamos considerar os seguintes números hipotéticos.

Article content
Com o crescimento da empresa, quatro desafios começaram a surgir.

Como entregar novas funcionalidades sem comprometer a estabilidade?
Como identificar transações fraudulentas em tempo real?
Como detectar incidentes antes que afetem milhares de clientes?
Como oferecer atendimento inteligente com segurança e confiabilidade?

Vamos entender como a engenharia da TechPix poderia resolver cada um desses problemas.

1. DevOps — O ciclo de vida do software
A TechPix precisa implementar uma nova funcionalidade de agendamento de transferências Pix.

Uma alteração aparentemente simples pode envolver diversos componentes da arquitetura.

API de pagamentos.
Microsserviço de agendamento.
Banco de dados.
Mensageria.
Serviço de notificações.
Aplicativo mobile.

Como garantir que todas essas alterações sejam entregues com qualidade?

O DevOps aproxima desenvolvimento e operações por meio de cultura, colaboração, automação e responsabilidade compartilhada pelo software em produção.

Como funcionaria na TechPix?
Article content
A cada alteração, a aplicação passa por um processo automatizado de validação, construção e implantação.

A TechPix também poderia utilizar estratégias de Canary Deployment, liberando inicialmente a nova versão para 5% do tráfego.

Caso a taxa de erros ou a latência ultrapasse os limites estabelecidos, o processo de implantação poderá ser interrompido automaticamente.

Tecnologias utilizadas
GitHub Actions, Tekton, Docker, Kubernetes, Terraform, Argo CD, Prometheus e Grafana.

Métricas acompanhadas
Frequência de deployment.
Lead time de mudanças.
Taxa de falhas em mudanças.
Tempo de recuperação de deployments com falha.
Disponibilidade e latência.

O DevOps permite que a TechPix evolua seus produtos mantendo controle sobre os riscos de cada entrega.

2. MLOps — O ciclo de vida dos modelos de Machine Learning
Com o crescimento da base de clientes, a TechPix começa a enfrentar um aumento nas tentativas de fraude.

Inicialmente, a empresa utiliza um motor de regras determinísticas.

Por exemplo, uma transferência de alto valor realizada em um dispositivo recém-cadastrado pode exigir uma validação adicional.

O problema é que os padrões de fraude evoluem constantemente, e regras estáticas podem gerar muitos falsos positivos.

A empresa decide desenvolver um modelo de Machine Learning para calcular o risco de cada transação.

Surge então um novo desafio de engenharia.

Como garantir que esse modelo continue funcionando adequadamente depois de entrar em produção?

É aqui que entra o MLOps.

Como funcionaria na TechPix?
Article content
O modelo poderia utilizar características como as seguintes.

Valor médio das transferências.
Frequência de transações.
Histórico de dispositivos.
Horário da operação.
Comportamento transacional.
Relacionamento com o destinatário.

Durante uma transferência, o serviço de pagamentos consulta o modelo antifraude.

Article content
O problema do Data Drift
Imagine que, durante a Black Friday, os clientes começam a realizar mais transações e movimentar valores maiores.

Os dados recebidos pelo modelo passam a apresentar uma distribuição diferente daquela utilizada durante o treinamento.

Esse fenômeno é conhecido como Data Drift.

Já o Concept Drift acontece quando muda a relação entre as características observadas e o resultado que o modelo precisa prever.

Ambos exigem acompanhamento. Detectar drift, por si só, não significa que um modelo precise ser retreinado imediatamente. É necessário avaliar o impacto na sua capacidade preditiva.

Tecnologias utilizadas
Python, MLflow, Apache Airflow, Feast, Kubeflow, KServe e Evidently.

Métricas acompanhadas
Precisão e recall.
Falsos positivos e falsos negativos.
PR-AUC.
Data Drift.
Latência de inferência.
Prejuízo financeiro relacionado a fraudes.

O MLOps permite que a TechPix trate dados, experimentos e modelos como ativos versionados, reproduzíveis e monitorados.

3. AIOps — Inteligência artificial aplicada à operação
São 18h de uma sexta-feira.

A TechPix começa a receber reclamações de clientes que estão enfrentando lentidão ao realizar transferências.

Em poucos minutos, diferentes alertas são disparados.

Aumento da latência no serviço de pagamentos.
Crescimento da utilização de CPU.
Saturação do pool de conexões.
Aumento do consumer lag no Kafka.
Elevação da taxa de erros HTTP 500.
Reinicialização de pods no Kubernetes.

O time de engenharia precisa descobrir se está enfrentando seis incidentes diferentes ou diferentes sintomas de um mesmo problema.

É nesse cenário que o AIOps pode ajudar.

AIOps significa Artificial Intelligence for IT Operations e utiliza inteligência artificial, aprendizado de máquina e técnicas de análise de dados para apoiar a operação de sistemas.

Como funcionaria na TechPix?
Article content


Ao analisar os dados de observabilidade, a plataforma identifica a seguinte sequência hipotética.

Article content


A partir dessa correlação, o sistema poderia apresentar uma hipótese de investigação.

A degradação do serviço de pagamentos começou após o último deployment. Os traces indicam aumento do tempo de execução das consultas ao PostgreSQL, seguido de saturação do pool de conexões. Recomenda-se investigar as alterações realizadas na camada de persistência.
Com essa informação, o time consegue direcionar sua investigação e validar a causa raiz.

Dependendo das políticas operacionais da empresa, determinadas ações também podem ser automatizadas.

Interromper um rollout.
Executar um rollback previamente autorizado.
Abrir um incidente.
Acionar o time responsável.
Executar um runbook de recuperação.

Em um ambiente financeiro, ações automatizadas precisam respeitar limites operacionais, permissões, auditoria e mecanismos de recuperação.

Tecnologias utilizadas
Dynatrace, Grafana, OpenTelemetry, Prometheus, Elastic, Datadog e PagerDuty.

Métricas acompanhadas
MTTD — tempo médio de detecção.
MTTR — tempo médio de recuperação.
Taxa de falsos alertas.
Incidentes correlacionados corretamente.
Percentual de remediações automatizadas bem-sucedidas.

O AIOps ajuda a TechPix a reduzir o tempo gasto na investigação de incidentes e a melhorar a confiabilidade dos seus serviços.

4. LLMOps — O ciclo de vida das aplicações de IA generativa
A TechPix decide implementar um assistente inteligente dentro do seu aplicativo.

O objetivo é permitir que o cliente faça perguntas em linguagem natural.

Por que meu Pix foi recusado?
Conectar uma aplicação a um Large Language Model (LLM) é apenas uma parte da solução.

A empresa precisa garantir que o assistente consulte informações corretas, respeite as permissões do cliente, proteja dados sensíveis e mantenha custos operacionais sustentáveis.

É aqui que entra o LLMOps.

Como funcionaria na TechPix?
Article content
Imagine que um cliente faça a seguinte pergunta.

"Por que meu Pix de R$ 1.500 foi recusado?"

O orquestrador precisa identificar a intenção, consultar os serviços autorizados e recuperar o motivo da recusa.

A API de pagamentos poderia retornar o seguinte resultado.

{
  "status": "REJECTED",
  "reason": "DAILY_LIMIT_EXCEEDED",
  "amount": 1500.00,
  "availableLimit": 800.00
}
Com essas informações, o modelo poderia gerar a resposta.

Sua transferência de R$ 1.500 não foi concluída porque seu limite diário disponível é de R$ 800. Você pode consultar ou solicitar uma alteração de limite na área Pix do aplicativo.
A informação financeira é fornecida pelo sistema transacional. O modelo é responsável por interpretar o contexto e produzir uma resposta compreensível.

O desafio das avaliações
Na engenharia tradicional, conseguimos escrever um teste automatizado verificando se uma função retorna determinado valor.

Em aplicações generativas, diferentes respostas podem estar semanticamente corretas.

Por isso, a TechPix precisa implementar uma estratégia de Evals, ou avaliações sistemáticas.

Article content
Uma simples alteração de prompt pode melhorar um cenário e prejudicar outros dezenas de casos.

Por esse motivo, prompts, modelos, estratégias de recuperação de contexto e ferramentas precisam ser versionados e submetidos a testes de regressão.

Pipeline de LLMOps
Article content


Tecnologias utilizadas
Langfuse, LangWatch, OpenTelemetry, LangGraph, Ragas, pgvector, Amazon Bedrock e APIs de modelos de linguagem.

Métricas acompanhadas
Taxa de alucinação.
Custo por interação.
Consumo de tokens.
Time to First Token (TTFT).
Qualidade das respostas.
Taxa de resolução do atendimento.
Precisão na seleção de ferramentas.

O LLMOps permite que a TechPix evolua suas aplicações generativas com critérios mensuráveis de qualidade, segurança e custo.

5. Como essas quatro disciplinas coexistem?
Agora que entendemos cada uma delas, vamos observar uma visão integrada da arquitetura da TechPix.

Article content
Essas disciplinas compartilham infraestrutura, práticas de engenharia, mecanismos de observabilidade e processos de entrega.

O que muda é principalmente o objeto gerenciado e os critérios utilizados para avaliar seu comportamento.

6. Qual é a diferença entre elas?
Article content
Vale destacar uma diferença conceitual importante.

DevOps, MLOps e LLMOps estão diretamente relacionados às práticas de engenharia e ao ciclo de vida das suas respectivas soluções.

O AIOps utiliza inteligência artificial para melhorar a própria operação tecnológica, podendo inclusive depender de práticas de MLOps e LLMOps para manter seus componentes inteligentes.

7. Uma única transferência Pix envolvendo as quatro disciplinas
Imagine que a Mariana, cliente da TechPix, deseja realizar uma transferência de R$ 2.000.

DevOps

O serviço responsável pela transferência foi implantado por uma pipeline automatizada, passou por testes de integração e está executando em um cluster Kubernetes.

MLOps

Durante a transferência, um modelo de Machine Learning avalia o risco da operação e identifica a necessidade de uma validação adicional.

AIOps

Enquanto isso, a plataforma de observabilidade identifica um aumento anormal na latência do serviço antifraude e correlaciona o comportamento com uma implantação recente.

LLMOps

Mariana acessa o assistente virtual para entender por que sua transferência está pendente. O assistente consulta os serviços autorizados e fornece uma orientação baseada no estado atual da operação.

Tudo isso pode acontecer em uma única jornada de negócio.

Conclusão
A engenharia de software está ampliando suas responsabilidades.

Durante muitos anos, grande parte dos esforços de engenharia esteve concentrada em desenvolver, testar, implantar e monitorar aplicações.

Hoje, também precisamos lidar com a qualidade dos dados, o comportamento probabilístico dos modelos, a evolução dos padrões de negócio, a confiabilidade das respostas generativas e os custos de inferência.

Cada uma dessas disciplinas exige conhecimentos específicos, mas todas compartilham fundamentos importantes.

Automação.
Observabilidade.
Versionamento.
Segurança.
Governança.
Experimentação.
Melhoria contínua.

O grande desafio para arquitetos e engenheiros é compreender quando aplicar cada uma dessas práticas, quais problemas elas resolvem e quais complexidades introduzem na arquitetura.

Engenharia de software na prática
Na Tech na Prática, utilizamos a TechPix como estudo de caso na formação FintechDev, permitindo que os alunos explorem desafios de engenharia dentro de um contexto financeiro.

Ao longo da formação, abordamos temas como arquitetura de software, sistemas distribuídos, processamento de pagamentos, mensageria, consistência de dados, resiliência, observabilidade, recuperação de desastres e inteligência artificial aplicada.

A proposta é desenvolver a capacidade de tomar decisões arquiteturais, compreender os trade-offs e entender como diferentes tecnologias se complementam na construção de sistemas reais.

E você, como estruturaria a engenharia da TechPix? Sua empresa já trabalha com essas quatro disciplinas?

Conheça a Tech na Prática em technapratica.com.br.

#TechNaPratica #FintechDev #TechPix #DevOps #MLOps #AIOps #LLMOps #AIEngineering #SoftwareArchitecture #SystemDesign #EngenhariaDeSoftware #InteligenciaArtificial

===
