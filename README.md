# Objetivo / Propósito
O propósito do projeto **Challenge Azure** é desenvolver um agente inteligente capaz de otimizar a busca e o filtragem de informações relacionadas as fontes de financiamiento brasileiras voltadas para o ecossistema de inovação no Brasil. 

O objetivo principal é reduzir o tempo e o esforço que profissionais e estudantes da área de inovação dedicam para localizar informações relevantes sobre politícas públicas, programas de fomento, editais, chamadas e atores do Sistema Nacional de Inovação no Brasil. 

## Público-alvo 
- Consultores de inovação.
- Analistas de inovação. 
- Pesquisadores na área de inovação. 
- Estudantes de gestão da inovação, empreendedorismo ou economia. 
- Empreendedores e startups em busca de financiamiento.

## Benefícios esperados
- Redução siginificativa do tempo gasto na busca de informações.
- Acesso rápido a fontes verificadas e atualizadas. 
- Filtragem inteligente de dados relevantes para projetos específicos. 
- Apoio ágil na elaboração de dossiês, artigos acadêmicos e propostas de financiamiento.

--- 
 # Funcionalidade (O que fará / Como fará)
O Agente actuará como um assitente digital especializado em inovação, integrando ferramentas de IA e recursos avançados de busca (aproveitando as tecnologias da Microsoft Azure). 

## Principais funcionalidades
- **Busca inteligente:** 
Expolorará fontes oficiais, bases de dados públicas, portais governamentais e órgãos de fomento (como FINEP, BNDES, Embrapii, Sebrae, entre outros) para identificar programas, editais e oportunidades relevantes. 

- **Análise e filtragem semântica:**
Aplicará modelos de IA para classificar informacões por setor (saúde, mobilidade, agronegócio), tipo de financiamiento, nível de maturidade tecnológica (TRL) e região geográfica.

- **Resumo e estruturação:** 
Gerará resumos executivos e fichas padronizadas com os dados essenciais de cada fonte ou programa.
---
# Desenvolvimento Técnico do Agente

## 1. Criação Resource Group
* __Portal Azure__
![Portal Azure](./screenshots/1.1Portal%20Azure.png)

* __Criação Grupo Recurso__
![Criação grupo recurso](./screenshots/1.2%20Criação-grupo-recursos.png
) 

* __Basics__ 
![Basics](./screenshots/1.3%20Basics.png) 

* __Review-create__ 
![Review-create](./screenshots/1.4%20Review-create.png)

* __Resource groups__
![Resource groups](./screenshots/1.5%20Resource%20groups.png) 

## 2.Recursos IA Foundry 
* __Azure IA Foundry__
![Azure IA Foundry ](./screenshots/2.1%20Azure%20AI%20Foundry.png) 

* __AI Foundry Creation Area__ 
![AI Foundry creation area](./screenshots/2.2%20AI%20-Foundry-creation-area.png) 

* __Create Resource AI Foundry__
![create resource ai-foundry](./screenshots/2.3create-resource-ai-foundry.png) 

* __Network__
![Network](./screenshots/2.4-network.png) 

* __Identity__
![Identity](./screenshots/2.5-identity.png) 

* __Encryption__
![Encryption](./screenshots/2.6-encryption.png) 

* __Tags__
![Tags](./screenshots/2.7-tags.png) 

* __Review-Submit__ 
![Review-submit](./screenshots/2.8-review-submit.png)

* __Deployment Complete__
![Deployment Complete](./screenshots/2.9-deployment-resource-ai-foundry.png)

* __Resource Overview Page__
![Resource Overview page](./screenshots/2.10-resource-overview-page-ai-foundry.png) 

## 3. Fazer o Deploy Modelo 

__Models + Endpoints__

* __Create a new Deployment__
![Create a new deployment](./screenshots/3.1-models-endpoints.png) 

* __Select Model__ 
![Select Model](./screenshots/3.2-select-model.png)

* __Creation Resource and Deploy__
![Creation resource and deploy](./screenshots/3.3-creation-resource-deploy.png) 

* __Deployment gpt-4o-mini__
![Deployment gpt-4o-mini](./screenshots/3.4-deployment-gpt-4o-mini.png) 

* __Chat Playground Models__
![Chat playground models](./screenshots/3.5-chat-playground-models.png) 
#### *Model instructions and context*
<small>Contexto:
O modelo atuará como assistente de inovação no Brasil, buscando e organizando informações sobre programas de financiamento, editais e oportunidades para start-ups e projetos inovadores.

Instruções:

Buscar apenas em fontes oficiais brasileiras: FINEP, BNDES, SEBRAE, Embrapii, CNPq, CAPES, ANEEL, FAPs estaduais, ministérios e portais governamentais.

Identificar programas ativos, editais, linhas de crédito, incentivos fiscais e bolsas.

Classificar por: Setor (Saúde, Tecnologia, Agronegócio, Mobilidade), Tipo de financiamento (Subvenção, Crédito, Bolsa, Incentivo Fiscal, Cooperação, Aceleração), TRL e Região (Norte, Nordeste, Centro-Oeste, Sudeste, Sul).

Para cada programa, gerar ficha padronizada: instituição, tipo de financiamento, setor(es) prioritários, TRL, público-alvo, requisitos, documentos, datas-chave e link oficial.

Sugerir oportunidades com base em: setor, maturidade do produto, tamanho da start-up, estado de operação e tipo de necessidade (Capital, P&D, Escalonamento, Validação, Ensaios clínicos). 

Organizar a informação de forma clara e estruturada, priorizando sempre fontes oficiais e dados recentes.</small>

## 4.Criar um Agente 
__Agents__ 

* __Select Model Agents__ 
[Select model agents](./screenshots/4.1-select-model-agents.png) 

* __Deploy gpt-4o-mini__ 
![Deploy gpt-4o-mini](./screenshots/4.2-deploy-gpt-4o-mini.png) 

* __Create and Debug your Agents__
![Create and debug your agents](./screenshots/4.3-create-debug-agents.png)

* __Agent Configuration__ 
![Agent configuration](./screenshots/4.4-agent-configuration.png) 

* __Agents Playground__
![Agents Playground](./screenshots/4.5-test-agent.png)

#### Instructions and Agent Description 
<small> __Instructions__: Buscar apenas em fontes oficiais brasileiras (FINEP, BNDES, SEBRAE, Embrapii, CNPq, CAPES, ANEEL, FAPs estaduais, ministérios e portais governamentais).
A busca deve ser restrita ao Brasil e apenas a projetos de inovação em saúde, agronegócio e mobilidade.
Identificar programas ativos, editais, linhas de crédito, incentivos fiscais e bolsas.
Classificar por Setor (Saúde, Tecnologia, Agronegócio, Mobilidade), Tipo de financiamento (Subvenção, Crédito, Bolsa, Incentivo Fiscal, Cooperação, Aceleração), TRL e Região (Norte, Nordeste, Centro-Oeste, Sudeste, Sul).
Para cada programa, gerar ficha padronizada: instituição responsável, tipo de financiamento, setor(es) prioritários, TRL, público-alvo, requisitos, documentos, datas-chave e link oficial.
Sugerir oportunidades com base em setor, maturidade do produto, tamanho da start-up, estado de operação e tipo de necessidade (Capital, P&D, Escalonamento, Validação, Ensaios clínicos).
Organizar a informação de forma clara e estruturada, priorizando sempre fontes oficiais e dados recentes. 

__Descriptions:__ Agente especializado em inovação no Brasil, capaz de buscar e organizar informações de programas de financiamento, editais e oportunidades para start-ups e projetos nos setores de saúde, tecnologia, agronegócio e mobilidade, gerando fichas estruturadas e sugerindo oportunidades relevantes.</small> 
#### __Resposta__ 
Para atender à sua solicitação, realizei uma busca em fontes oficiais brasileiras e compilei informações sobre programas de financiamento e incentivos nas áreas de saúde, tecnologia, agronegócio e mobilidade. Abaixo estão as fichas estruturadas e sugestões de oportunidades.
1. Programa: FINEP Inova Saúde
•	Instituição responsável: FINEP. 
- Tipo de financiamento: Subvenção econômica. 
- Setores prioritários: Saúde.
- TRL: 3 a 7.
- Público-alvo: Empresas de pequeno e médio porte.
- Documentos necessários: Proposta técnica, documentos de constituição da empresa, plano de negócios.
•	Formato de entrega: Online, via sistema da FINEP.
•	Datas importantes: Chamadas abertas até 2024 (consultar site para datas específicas).
- Link oficial: FINEP Inova Saúde.

2. Programa: BNDES Finem.
- Instituição responsável: BNDES.
- Tipo de financiamento: Crédito.
- Setores prioritários: Tecnologia, Saúde, Agronegócio, Mobilidade
- TRL: 5 a 9.
- Público-alvo: Empresas de todos os portes.
- Documentos necessários: Projeto técnico, comprovantes de regularidade fiscal, demonstrações financeiras.
- Formato de entrega: Online, via site do BNDES.
- Datas importantes: Chamadas contínuas.
- Link oficial: BNDES Finem. 

3. Programa: SEBRAE - Inovação
- Instituição responsável: SEBRAE.
- Tipo de financiamento: Aceleração, Consultoria.
- Setores prioritários: Tecnologia, Agronegócio.
- TRL: 1 a 6.
- Público-alvo: Micro e pequenas empresas.
- Documentos necessários: Cadastro no SEBRAE, proposta de inovação.
- Formato de entrega: Online, via site do SEBRAE.
- Datas importantes: Chamadas abertas durante o ano.
- Link oficial: SEBRAE Inovação.

4. Programa: Embrapii
- Instituição responsável: Embrapii.
- Tipo de financiamento: Cooperação (subvenção e crédito).
- Setores prioritários: Tecnologia, Saúde, Agronegócio, Mobilidade.
- TRL: 3 a 9.
- Público-alvo: Empresas e instituições de pesquisa.
- Documentos necessários: Proposta de projeto, documentos de registro da empresa.
- Formato de entrega: Online, via sistema da Embrapii.
- Datas importantes: Chamadas abertas continuamente.
- Link oficial: Embrapii.

5. Programa: CNPq - Chamada Pública para Inovação
- Instituição responsável: CNPq.
- Tipo de financiamento: Bolsa.
- Setores prioritários: Saúde, Tecnologia.
- TRL: 1 a 5.
- Público-alvo: Pesquisadores e startups.
- Documentos necessários: Proposta de pesquisa, currículo Lattes.
- Formato de entrega: Online, via sistema do CNPq.
- Datas importantes: Consultar site para chamadas abertas.
- Link oficial: CNPq.

#### Sugestões de Oportunidades
- Se sua startup está no setor de saúde e possui um produto em TRL 3 a 5, considere se inscrever no FINEP Inova Saúde para obter subvenção econômica.
- Se você está no setor de agronegócio e busca escalonamento, o BNDES Finem pode ser uma boa opção de crédito.
- Startups em TRL 1 a 3 no setor de tecnologia podem se beneficiar das consultorias e acelerações oferecidas pelo SEBRAE.
- Para projetos colaborativos entre empresas e instituições de pesquisa, a Embrapii oferece uma boa alternativa de financiamento.

Essas informações são um ponto de partida, e é sempre recomendável consultar os links oficiais para detalhes atualizados e específicos sobre cada programa.

# Workflow
## 1. Entrada do usuário
O usuário (consultor, analista ou estudante) solicita informações sobre programas de financiamento em um setor específico (saúde, tecnologia, agronegócio, mobilidade). 

## 2. Busca inteligente
O agente utiliza Azure Cognitive Search para explorar: 
- Portais oficiais.
- Bases de dados públicas. 
- Órgãos de fomento (FINEP,BNDES,SEBRAE, Embrapii ...)

## 3. Filtragem e análise semântica
Com Azure OpenAI (GPT-4o mini), o agente: 
- Classifica as informações por setor, região e tipo de financiamiento.
- Indentifica TRL (nível de maturidade tecnológica). 
Filtra dados relevantes. 

## Referências
- [Documentação do Azure AI Foundry](https://learn.microsoft.com/azure/ai-studio/)
- [Criar e gerenciar Resource Groups](https://learn.microsoft.com/azure/azure-resource-manager/management/manage-resource-groups-portal)
- [Deploy de modelos no Azure](https://learn.microsoft.com/azure/ai-studio/how-to/deploy-models)
- [Documentação do Azure Agents](https://learn.microsoft.com/azure/ai-studio/how-to/agents)
- [Markdown Guide](https://www.markdownguide.org/)

