**Histórico de Revisão**

**Data** | **Versão** | **Descrição** | **Autor(es)**
---------|------------|---------------|---------------
06/04/2017 | 0.1      | Criação do padrão do documento | Cauê Mateus
07/04/2017 | 0.2      | Detalhamento da Metodologia | Victor Hugo

# Sumário
[1. Introdução](https://github.com/projectBottini/fga-ds-bottini-2017-1/wiki/Documento-de-Vis%C3%A3o/_edit#1-introdu%C3%A7%C3%A3o)
* [1.1 Propósito](https://github.com/projectBottini/fga-ds-bottini-2017-1/wiki/Documento-de-Vis%C3%A3o/_edit#11-prop%C3%B3sito)
* [1.2 Escopo](https://github.com/projectBottini/fga-ds-bottini-2017-1/wiki/Documento-de-Vis%C3%A3o/_edit#12-escopo)
* [1.3 Visão Geral](https://github.com/projectBottini/fga-ds-bottini-2017-1/wiki/Documento-de-Vis%C3%A3o/_edit#13-vis%C3%A3o-geral)
* [1.4 Definições e Abreviações](https://github.com/projectBottini/fga-ds-bottini-2017-1/wiki/Documento-de-Vis%C3%A3o/_edit#14-defini%C3%A7%C3%B5es-e-abrevia%C3%A7%C3%B5es)

[2. Detalhamento da metodologia](https://github.com/projectBottini/fga-ds-bottini-2017-1/wiki/Documento-de-Vis%C3%A3o/_edit#2-detalhamento-da-metodologia)
* [2.1 Metodologia escolhida](https://github.com/projectBottini/fga-ds-bottini-2017-1/wiki/Documento-de-Vis%C3%A3o/_edit#21-metodologia-escolhida)
* [2.2 Motivo da escolha](https://github.com/projectBottini/fga-ds-bottini-2017-1/wiki/Documento-de-Vis%C3%A3o/_edit#22-motivo-da-escolha)
* [2.3 Processo](https://github.com/projectBottini/fga-ds-bottini-2017-1/wiki/Documento-de-Vis%C3%A3o/_edit#23-processo)
* [2.4 Papéis](https://github.com/projectBottini/fga-ds-bottini-2017-1/wiki/Documento-de-Vis%C3%A3o/_edit#24-pap%C3%A9is)

[3. Requisitos](https://github.com/projectBottini/fga-ds-bottini-2017-1/wiki/Documento-de-Vis%C3%A3o/_edit#3-requisitos)
* [3.1 Requisitos funcionais](https://github.com/projectBottini/fga-ds-bottini-2017-1/wiki/Documento-de-Vis%C3%A3o/_edit#31-requisitos-funcionais)
* [3.2 Requisitos não-funcionais](https://github.com/projectBottini/fga-ds-bottini-2017-1/wiki/Documento-de-Vis%C3%A3o/_edit#32-requisitos-n%C3%A3o-funcionais)

# 1. Introdução
## 1.1 Propósito


## 1.2 Escopo


## 1.3 Visão geral


## 1.4 Definições e abreviações
Abreviações:
* SAFe: Scale Agile Framework;
* RUP: Rational UnifiedProcess;
* PO: Product Owner;
* SM: Scrum Master;
* DT: Development Team;
* RF: Requisito funcional;
* RNF: Requisito não-funcional.

# 2. Detalhamento da Metodologia
## 2.1 Metodologia escolhida
Neste projeto a abordagem escolhida para o desenvolvimento foi a metodologia ágil. Essa metodologia utiliza os conceitos do Scrum, que foi desenvolvido para pequenas equipes e de um desenvolvimento rápido e interativo entre os membros.

## 2.2 Motivo da escolha
O projeto desta disciplina de tema aberto e que possui um prazo pequeno entre seus pontos de controle, a metodologia ágil é a mais adequada, pois esta preza que os artefatos propostos devam ser entregues em um tempo pequeno para que o cliente veja a evolução do projeto. Como este projeto não possui um cliente real, podemos escolher um membro do grupo que será o cliente e ele terá os papeis de cliente na metodologia ágil.

## 2.3 Processo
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

## 2.4 Papéis
O Scrum é a metodologia dentro do Framework SAFe voltado para a equipe de desenvolvimento. Esse método possui diversos papeis que se seguidos à risca levam a equipe de desenvolvimento ao sucesso na sprint. 

Agora serão detalhados os papeis do Scrum para melhor desenvolver como será feito este projeto:

**PO:** O responsável por esta atividade é o próprio cliente. 
O PO junto com a equipe de desenvolvimento elaboram a parte escrita das histórias de usuário. Essas histórias após serem escritas, o PO elabora os critérios de aceitação, que são utilizados para validar a entrega daquela história ao final da Sprint. 

**SM:** É responsável por supervisionar a equipe de desenvolvimento: se tudo está saindo certo, se o priorizado para aquela Sprint vai ser entregue e se todos os princípios e práticas do Scrum estão sendo seguidas. 

**DT:** É responsável pela elaboração das histórias de usuário. Essa equipe também deve seguir os princípios e práticas do Scrum e desenvolver as histórias de usuário atendendo a todos os critérios de aceitação vindos do PO. 

# 3. Requisitos
## 3.1 Requisitos funcionais


## 3.2 Requisitos não-funcionais
