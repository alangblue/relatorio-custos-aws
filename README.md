# RELATÓRIO DE IMPLEMENTAÇÃO DE SERVIÇOS AWS

Data: 24/05/2026
Empresa: Abstergo Industries 
Responsável: Alan Gonzaga de Souza

## Introdução
Este relatório apresenta o processo de implementação de ferramentas na empresa Abstergo Industries, realizado por Alan Gonzaga de Souza. O objetivo do projeto foi elencar 3 serviços AWS, com a finalidade de realizar diminuição de custos imediatos.

## Descrição do Projeto
O projeto de implementação de ferramentas foi dividido em 3 etapas, cada uma com seus objetivos especí­ficos. A seguir, serão descritas as etapas do projeto:

Etapa 1: 
- Nome da ferramenta: Amazon EC2 (Elastic Compute Cloud) com Auto Scaling
- Foco da ferramenta: Infraestrutura de servidores sob demanda com escalonamento automático
- Descrição de caso de uso:
A Abstergo Industries atualmente mantém servidores físicos (on-premise) para sustentar seus sistemas de gestão de pedidos, ERP e comunicação com farmácias clientes. Esses servidores operam com capacidade ociosa em períodos de baixo movimento (madrugadas, finais de semana) e sobrecarregados em picos sazonais (campanhas de vacinação, flu season).
Com a migração para o Amazon EC2 com Auto Scaling, a empresa passa a provisionar instâncias de computação apenas quando necessário, pagando exclusivamente pelo uso real. O Auto Scaling detecta automaticamente a demanda e adiciona ou remove instâncias, eliminando o custo fixo de hardware subutilizado. Estima-se uma redução de 40% a 60% nos custos de infraestrutura computacional ao substituir servidores físicos por instâncias EC2 reservadas ou Spot.

Etapa 2: 
- Nome da ferramenta: Amazon S3 (Simple Storage Service) com S3 Intelligent-Tiering
- Foco da ferramenta: Armazenamento inteligente e econômico de documentos e dados regulatórios
- Descrição de caso de uso:
Como distribuidora farmacêutica, a Abstergo Industries é obrigada por lei a manter documentação extensiva: notas fiscais eletrônicas, certificados de análise de medicamentos, laudos da ANVISA, registros de rastreabilidade e contratos com farmácias parceiras. Esses documentos acumulam-se ao longo dos anos e representam alto custo de armazenamento em servidores locais ou sistemas legados.
O Amazon S3 com Intelligent-Tiering analisa automaticamente o padrão de acesso de cada arquivo e o move entre camadas de custo (frequente, infrequente e arquivo) sem intervenção manual. Documentos acessados raramente — como registros de lotes antigos — são movidos para camadas de baixíssimo custo automaticamente. Com isso, projeta-se uma redução de até 70% nos custos de armazenamento de dados frios, mantendo acesso imediato quando necessário e total conformidade com a rastreabilidade exigida pela ANVISA.

Etapa 3: 
- Nome da ferramenta: Amazon RDS (Relational Database Service)
- Foco da ferramenta: Banco de dados gerenciado para controle de estoque, pedidos e clientes
- Descrição de caso de uso:
O controle de estoque e de pedidos de uma distribuidora farmacêutica exige um banco de dados relacional robusto, disponível 24/7, com backups confiáveis e alta segurança — dado que medicamentos controlados exigem rastreabilidade completa. Hoje, a Abstergo Industries arca com os custos de licenciamento, manutenção e administração de um banco de dados on-premise, além de investimentos em redundância e disaster recovery.
O Amazon RDS oferece um banco de dados relacional totalmente gerenciado (compatível com MySQL, PostgreSQL ou SQL Server), com backups automáticos, patches de segurança, replicação Multi-AZ para alta disponibilidade e escalabilidade de leitura via Read Replicas. A AWS assume toda a administração do banco, eliminando a necessidade de um DBA dedicado para tarefas operacionais rotineiras. A estimativa de economia é de 35% a 50% nos custos totais de banco de dados, considerando licenças, hardware e mão de obra especializada.



## Conclusão
A implementação de ferramentas AWS na empresa Abstergo Industries tem como esperado a redução significativa de custos operacionais de TI, com estimativa de economia consolidada entre 45% e 65% nos gastos com infraestrutura, armazenamento e banco de dados. Além da redução de custos imediatos, os serviços implementados trazem ganhos de escalabilidade, segurança, conformidade regulatória e disponibilidade operacional, o que aumentará a eficiência e a produtividade da empresa. Recomenda-se a continuidade da utilização das ferramentas implementadas e a busca por novas tecnologias que possam melhorar ainda mais os processos da empresa.

## Anexos

![Dashboard](dashboard-aws-dio.png)

Assinatura do Responsável pelo Projeto:

Alan Gonzaga de Souza
