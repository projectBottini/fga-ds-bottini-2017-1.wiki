**Histórico de Revisão**

**Data** | **Versão** | **Descrição** | **Autor(es)**
---------|------------|---------------|---------------
06/04/2017 | 0.1      | Criação do padrão do documento | Cauê Mateus
07/04/2017 | 0.2      | Detalhamento da Metodologia | Victor Hugo
10/04/2017 | 0.3      | Descrição do Projeto e definição de escopo | Luiz Guilherme
11/04/2017 | 0.4      | Requisitos | Cauê Mateus
19/05/2017 | 0.5      | Adaptação da mudança de escopo | Cauê Mateus

# Sumário
[1. Introdução](https://github.com/projectBottini/fga-ds-bottini-2017-1/wiki/Documento-de-Vis%C3%A3o/#1-introdu%C3%A7%C3%A3o)
* [1.1 Propósito](https://github.com/projectBottini/fga-ds-bottini-2017-1/wiki/Documento-de-Vis%C3%A3o/#11-prop%C3%B3sito)
* [1.2 Escopo](https://github.com/projectBottini/fga-ds-bottini-2017-1/wiki/Documento-de-Vis%C3%A3o/#12-escopo)
* [1.3 Visão Geral](https://github.com/projectBottini/fga-ds-bottini-2017-1/wiki/Documento-de-Vis%C3%A3o/#13-vis%C3%A3o-geral)
* [1.4 Definições e Abreviações](https://github.com/projectBottini/fga-ds-bottini-2017-1/wiki/Documento-de-Vis%C3%A3o/#14-defini%C3%A7%C3%B5es-e-abrevia%C3%A7%C3%B5es)

[2. Posicionamento](https://github.com/projectBottini/fga-ds-bottini-2017-1/wiki/Documento-de-Vis%C3%A3o/_edit#2-posicionamento)
* [2.1 Oportunidade de Negócios](https://github.com/projectBottini/fga-ds-bottini-2017-1/wiki/Documento-de-Vis%C3%A3o/#21-oportunidade-de-neg%C3%B3cios)
* [2.2 Instrução do Problema](https://github.com/projectBottini/fga-ds-bottini-2017-1/wiki/Documento-de-Vis%C3%A3o/#22-instru%C3%A7%C3%A3o-do-problema)
* [2.3 Instrução de Posição do Produto](https://github.com/projectBottini/fga-ds-bottini-2017-1/wiki/Documento-de-Vis%C3%A3o/#23-instru%C3%A7%C3%A3o-de-posi%C3%A7%C3%A3o-do-produto)

[3. Descrições das Partes Interessadas e dos Usuários](https://github.com/projectBottini/fga-ds-bottini-2017-1/wiki/Documento-de-Vis%C3%A3o/#3-descri%C3%A7%C3%B5es-das-partes-interessadas-e-dos-usu%C3%A1rios)
* [3.1 Demografia dos Mercados](https://github.com/projectBottini/fga-ds-bottini-2017-1/wiki/Documento-de-Vis%C3%A3o/#31-demografia-dos-mercados)
* [3.2 Resumo das Partes Interessadas](https://github.com/projectBottini/fga-ds-bottini-2017-1/wiki/Documento-de-Vis%C3%A3o/#32-resumo-das-partes-interessadas)
* [3.3 Resumo dos Usuários](https://github.com/projectBottini/fga-ds-bottini-2017-1/wiki/Documento-de-Vis%C3%A3o/#33-resumo-dos-usu%C3%A1rios)
* [3.4 Ambiente do Usuário](https://github.com/projectBottini/fga-ds-bottini-2017-1/wiki/Documento-de-Vis%C3%A3o/#34-ambiente-do-usu%C3%A1rio)
* [3.5 Perfis dos Usuários](https://github.com/projectBottini/fga-ds-bottini-2017-1/wiki/Documento-de-Vis%C3%A3o/#35-perfis-dos-usu%C3%A1rios)
* [3.6 Principais Necessidades dos Usuários ou das Partes Interessadas](https://github.com/projectBottini/fga-ds-bottini-2017-1/wiki/Documento-de-Vis%C3%A3o/#36-principais-necessidades-dos-usu%C3%A1rios-ou-das-partes-interessadas)
* [3.7 Alternativas à concorrência](https://github.com/projectBottini/fga-ds-bottini-2017-1/wiki/Documento-de-Vis%C3%A3o/#37-alternativas-e-concorr%C3%AAncia)

[4. Detalhamento da metodologia](https://github.com/projectBottini/fga-ds-bottini-2017-1/wiki/Documento-de-Vis%C3%A3o/_edit#4-detalhamento-da-metodologia)
* [4.1 Metodologia escolhida](https://github.com/projectBottini/fga-ds-bottini-2017-1/wiki/Documento-de-Vis%C3%A3o/_edit#41-metodologia-escolhida)
* [4.2 Motivo da escolha](https://github.com/projectBottini/fga-ds-bottini-2017-1/wiki/Documento-de-Vis%C3%A3o/_edit#42-motivo-da-escolha)
* [4.3 Processo](https://github.com/projectBottini/fga-ds-bottini-2017-1/wiki/Documento-de-Vis%C3%A3o/_edit#43-processo)
* [4.4 Papéis](https://github.com/projectBottini/fga-ds-bottini-2017-1/wiki/Documento-de-Vis%C3%A3o/_edit#44-pap%C3%A9is)

[5. Requisitos](https://github.com/projectBottini/fga-ds-bottini-2017-1/wiki/Documento-de-Vis%C3%A3o/_edit#5-requisitos)
* [5.1 Requisitos funcionais](https://github.com/projectBottini/fga-ds-bottini-2017-1/wiki/Documento-de-Vis%C3%A3o/_edit#51-requisitos-funcionais)
* [5.2 Requisitos não-funcionais](https://github.com/projectBottini/fga-ds-bottini-2017-1/wiki/Documento-de-Vis%C3%A3o/_edit#52-requisitos-n%C3%A3o-funcionais)

# 1. Introdução
## 1.1 Propósito
Este documento tem como objetivo concretizar as ideias necessárias para estruturação e utilização de um site de vendas de chatbots, utilizando no site o framework Meteor para backend e frontend com JavaScript e MongoDB como banco de dados e para o chatbot exemplo utilizando uma API de processamento de linguagem natural com inteligência artificial e NodeJS, um ambiente de gerenciamento de JavaScript.

## 1.2 Escopo
Os aspectos tratados nesse artefato são aqueles importantes e necessários para que um desenvolvedor entenda da concepção do projeto até sua implantação no mercado, porém não serão tratados aspectos técnicos, como arquitetura de servidores, tecnologias utilizadas e códigos-fonte utilizados.       

## 1.3 Visão Geral
Project Bottini é uma aplicação criada e idealizada na Universidade de Brasília, como parte da disciplina de Desenvolvimento de Software em 2017. O mercado eletrônico de pequenos comércios é ainda um cenário muito escuro, até para os próprios logistas, e Project Bottini busca aproximar o consumidor do comerciante, de forma simples e intuitiva.

É um projeto de código aberto, que busca aplicar e ampliar, dentro de um ambiente de desenvolvimento, a metodologia no processo de desenvolvimento de software e as boas práticas de desenvolvimento atuais, utilizando conceitos vistos no Rational Unified Process, na metodologia Agile e na programação extrema, o XP.

A criação do Project Bottini,  não concorre em um mesmo mercado que outros sites de vendas de chatbots, pois o mesmo não tenta rivalizar com grandes e-Commerces, mas sim auxiliar o micro empresário e seus clientes. Inicialmente, a aplicação será disponibilizada apenas em Português Brasileiro, com distruibuição livre e internacional.

O documento está organizado de acordo com a metodologia RUP, o Rational Unified Process, definindo o problema a ser resolvido, os requisitos do software, o momento do mercado no qual o projeto se encaixa, a utilização da aplicação desejada e os usuários, levantamentos sobre metodologia de desenvolvimento do software e os processos utilizados.

## 1.4 Definições e abreviações
Abreviações:
* SAFe: Scale Agile Framework;
* RUP: Rational UnifiedProcess;
* PO: Product Owner;
* SM: Scrum Master;
* DT: Development Team;
* RF: Requisito funcional;
* RNF: Requisito não-funcional.

# 2. Posicionamento          
## 2.1 Oportunidade de Negócios
Project Bottini é um projeto que busca contribuir para o mercado tecnológico de vendas e encomendas digitais de pequenos empresários com uma aplicação de conversa automatizada com processamento de linguagem natural. Além disso, permitindo o alavancamento de conhecimento de desenvolvedores que desejam ampliar seus conhecimentos e se introduzir ao desenvolvimento de inteligência artificial.
 
A aplicação web, desenvolvida nas disciplina de Desenvolvimento de Software, vem almeja lucrar inicialmente com essa ideia, mas sim devolver para a sociedade o investimento realizado nos alunos da Universidade de Brasília, no curso de Engenharia de Software.

## 2.2 Instrução do Problema
O problema à ser enfrentado é a falta de tecnologia para gerenciamento de pequenas vendas e a falta de incentivo ao comércio local. O impacto dessa centralização do comércio eletrônico em grandes aglomerados é o detrimento dos pequenos comércios, a geração de preços altos e a falta de competitividade. 

## 2.3 Instrução de Posição do Produto
O site de vendas de chatbots, existirá como ferramenta de venda de diversos chatbots, focada em diminuir as disparidades entre diferentes tipos de comércio e permitirá de forma simples compras, pedidos e encomendas.

# 3. Descrições das Partes Interessadas e dos Usuários  
## 3.1 Demografia dos Mercados
Atualmente não há dados concretos sobre a demografia do mercado de aplicativos de vendas onlines por meio de chatbots. Os dados serão atualizados posteriormente.             
     
## 3.2 Resumo das Partes Interessadas
Os envolvidos fundamentais são consumidores de todos os tipos, que desejam realizar uma compra de forma prática e automática, sem se preocupar em procurar uma loja online, realizar cadastros ou preencher longos formulários.

## 3.3 Resumo dos Usuários
Os maiores usuários do projeto são os comerciantes que realizam vendas diretamente ao público, e buscam automatizar o processo de vendas para poupar tempo e recursos humanos. Além disso, estudantes de tecnologia da informação, que desejam aumentar seus conhecimentos no ramo de inteligencia artificial, mesmo que de forma superficial e introdutória, porém entendendo a necessidade do mercado atual.

## 3.4 Ambiente do Usuário  
O ambiente utilizado será o Facebook Messenger, mensageiro do Facebook para Computadores e dispositivos móveis. Para desenvolvedores, é requerido uma instalação do NodeJS e da API, API.AI, um sistema operacional compatível para testes e um editor de texto para JavaScript.       
     
## 3.5 Perfis dos Usuários
| Representantes | Descrição | Tipo | Responsabilidades | Envolvimento |
| -------------- | --------- | ---- | ----------------- | ------------ |
| Comerciante | Comerciante que deseja automatizar suas vendas online por meio do Facebook | Pequeno e médio comerciante com uma página previamente criada na rede social | O comerciante será responsável pela configuração da aplicação em sua página e visualização dos pedidos enviados à ele | Médio |          

## 3.6 Principais Necessidades dos Usuários ou das Partes Interessadas
| Necessidade | Solução Atual | Soluções Propostas |
| ----------- | ------------- | ------------------ |
| Realizar vendas sem recursos humanos envolvidos | Atendimento por chat | A existência de um robô de chat, que atende sem a necessidade de um ser humano conversando com o consumidor |         

## 3.7 Alternativas e Concorrência     
Não é de conhecimento nenhum aplicativo semelhante em funcionamento.        

# 4. Detalhamento da Metodologia
## 4.1 Metodologia escolhida
Neste projeto a abordagem escolhida para o desenvolvimento foi a metodologia ágil. Essa metodologia utiliza os conceitos do Scrum, que foi desenvolvido para pequenas equipes e de um desenvolvimento rápido e interativo entre os membros.

## 4.2 Motivo da escolha
O projeto desta disciplina de tema aberto e que possui um prazo pequeno entre seus pontos de controle, a metodologia ágil é a mais adequada, pois esta preza que os artefatos propostos devam ser entregues em um tempo pequeno para que o cliente veja a evolução do projeto. Como este projeto não possui um cliente real, podemos escolher um membro do grupo que será o cliente e ele terá os papeis de cliente na metodologia ágil.

## 4.3 Processo
A metodologia ágil está incluída no Framework SAFe, que possui como um dos seus principais conceitos o de o menos documentação possível. Esse framework é baseado no modelo tradicional de projetos, o RUP, mas com a ideia de uma equipe quase que auto gerenciável e entregar somente o que agrega valor real para o cliente, pois na maioria dos casos o cliente não deseja receber a quantidade de documentos que é exigida no processo tradicional.

Como a ideia no ágil é mostrar os artefatos de em um tempo menor, as entregas possuem um tempo inferior ao do processo tradicional.
 
As entregas dos artefatos no Scrum são chamadas de Sprints. Uma sprint é uma entrega de uma pequena funcionalidade especificada para aquele período. Uma sprint normalmente possui um período de uma semana, podendo se extender até 4 semanas. 

No modelo tradicional, as separações das funcionalidades normalmente são mostradas no formato de casos de uso. O SAFe, os casos de uso são chamados de feature. Uma história de usuário é uma divisão em pequenas funcionalidades de uma feature, para que seja mais fácil a conclusão de uma feature ao fim de uma sprint. 

As histórias de usuário devem ser escritas pelo PO. A seguir será mostrado um exemplo de como são divididas as histórias de usuário: 

| Feature | Histórias de Usuário    
|---|:---:|
|Criar Usuário|Eu como usuário, desejo poder cadastrar um usuário na aplicação;| 
|Editar usuário|Eu como usuário, desejo poder editar o registro de um usuário na aplicação;| 
|Excluir usuário|Eu como usuário, desejo poder excluir o registro de um usuário na aplicação;| 
|Procurar usuário|Eu como usuário, desejo poder procurar um usuário a partir do nome.|

## 4.4 Papéis
O Scrum é a metodologia dentro do Framework SAFe voltado para a equipe de desenvolvimento. Esse método possui diversos papeis que se seguidos à risca levam a equipe de desenvolvimento ao sucesso na sprint. 

Agora serão detalhados os papeis do Scrum para melhor desenvolver como será feito este projeto:

**PO:** O responsável por esta atividade é o próprio cliente. 
O PO junto com a equipe de desenvolvimento elaboram a parte escrita das histórias de usuário. Essas histórias após serem escritas, o PO elabora os critérios de aceitação, que são utilizados para validar a entrega daquela história ao final da Sprint. 

**SM:** É responsável por supervisionar a equipe de desenvolvimento: se tudo está saindo certo, se o priorizado para aquela Sprint vai ser entregue e se todos os princípios e práticas do Scrum estão sendo seguidas. 

**DT:** É responsável pela elaboração das histórias de usuário. Essa equipe também deve seguir os princípios e práticas do Scrum e desenvolver as histórias de usuário atendendo a todos os critérios de aceitação vindos do PO. 

# 5. Requisitos
## 5.1 Requisitos funcionais
**RF. 1: Mostra opções**  
Descrição: Os usuários poderão ver as opções de produtos do estabelecimento.
Entrada: Opção desejada para ver mais sobre algum produto.
Processo: Sistema reconhece a opção e mostra o produto desejado para o cliente.
Saída: Opção selecionada é mostrada para o usuário.

**RF. 2: Mostra produtos** 
Descrição: Os usuários poderão ver a descrição do produto.
Entrada: Opção para visualizar o preço do produto ou comprar o produto.
Processo: Sistema reconhece a opção e mostra o preço do produto ou adiciona ele na lista de compra.
Saída: Caso opção de preço seja selecionada é mostrado o preço, caso a opção de adicionar a lista de compra for selecionada é mostrado uma mensagem que o produto foi adicionada a lista de compra.
 
**RF. 3: Mostra preços**  
Descrição: Os usuários poderão ver o preço do produto.
Entrada: Opção para comprar o produto.
Processo: Sistema reconhece a opção e adiciona o produto na lista de compra.
Saída: É mostrado uma mensagem que o produto foi adicionada a lista de compra.

**RF. 4: Venda de produto**  
Descrição: Os usuários poderão finalizar suas compras e escolherem tipo de pagamento, caso pagamento seja em dinheiro indicar qual nota será paga.
Entrada: Opção para finalizar compra e indicar tipo de pagamento.
Processo: Sistema reconhece opção e finaliza a compra pedindo tipo de pagamento, enviando pedido de compra para o estabelecimento.
Saída: É mostrada uma mensagem que a compra foi finalizada com sucesso e deixa uma estimativa de tempo de chegada do produto na casa da pessoa.

## 5.2 Requisitos não-funcionais
**RNF. 1: Facilidade de uso**  
Usuários deveram aprender a mexer com o sistema nas primeiras interações com ele.

**RNF. 2: Eficiência**  
O sistema deverá processar quantas requisições o cliente quiser durante a interação.

**RNF. 3: Confiabilidade**  
O sistema deverá ficar disponível 7/24.

**RNF. 4: Portabilidade**  
O sistema deverá executar no Google Chrome e no Firefox.

**RNF. 5: Implementação**  
O sistema deverá ser desenvolviddo no framework Meteor com linguagem javascript.

**RNF. 6: Padrão**  
O sistema será desenvolvido orientado a objeto.

**RNF. 7: Interoperabilidade**  
O sistema deverá se comunicar com o MongoDB.

**RNF. 8: Ético**  
O sistema não apresentará ao usuário quaisquer dado de cunho privativo.