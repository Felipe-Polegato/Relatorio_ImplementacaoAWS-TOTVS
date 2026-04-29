# RELATÓRIO DE IMPLEMENTAÇÃO DE SERVIÇOS AWS
Data: 29/04/2026
Empresa: Abstergo Industries

Responsável: Felipe Polegato

## Introdução
Este relatório apresenta o processo de implementação de ferramentas na empresa Abstergo Industries, realizado por Felipe Polegato. O objetivo do projeto foi elencar 3 serviços AWS, com a finalidade de realizar a diminuição de custos imediatos e otimizar a infraestrutura legada.

## Descrição do Projeto
O projeto de implementação de ferramentas foi dividido em 3 etapas, cada uma com seus objetivos específicos. A seguir, serão descritas as etapas do projeto:

### Etapa 1:

> Amazon S3

Armazenamento de Objetos e Ciclo de Vida

Migração de petabytes de dados de pesquisas clínicas e logs regulatórios para o S3. Utilização do S3 Intelligent-Tiering para mover automaticamente dados inativos para camadas de baixo custo, eliminando gastos com servidores físicos de armazenamento.

### Etapa 2:

> AWS Lambda

Computação Serverless (Sem Servidor)

Substituição de servidores ligados 24/7 que processavam relatórios periódicos e estoques. O código agora roda apenas quando necessário, cobrando por milissegundos de uso e zerando custos durante períodos de inatividade.

### Etapa 3:

> Amazon Aurora (Serverless)

Banco de Dados Relacional Gerenciado

Implementação de um banco de dados compatível com MySQL/PostgreSQL para substituir licenças caras de bancos locais. A versão Serverless ajusta a capacidade conforme a demanda dos pesquisadores, reduzindo custos em horários de baixo uso.

## Conclusão
A implementação de ferramentas na empresa Abstergo Industries tem como esperado a redução drástica de custos operacionais e a eliminação de gastos com hardware ocioso, o que aumentará a eficiência e a produtividade da empresa. Recomenda-se a continuidade da utilização das ferramentas implementadas e a busca por novas tecnologias que possam melhorar ainda mais os processos da empresa.
