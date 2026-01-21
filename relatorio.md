RELATÓRIO DE IMPLEMENTAÇÃO DE SERVIÇOS AWS



Projeto de Otimização de Custos em Nuvem



Data de início do projeto: 10/01/2026

Empresa: Abstergo Industries

Responsável pelo Projeto: Douglas Ferrari

Plataforma: Amazon Web Services (AWS)



1\. Introdução



Este relatório apresenta o processo de implementação de serviços em nuvem utilizando a Amazon Web Services (AWS) na empresa Abstergo Industries, conduzido por Douglas Ferrari.



O objetivo principal do projeto foi identificar, implementar e integrar três serviços AWS estratégicos, com foco na redução de custos operacionais imediatos, aumento de eficiência, escalabilidade e segurança da infraestrutura de TI.



A iniciativa faz parte de um plano de modernização tecnológica da empresa, substituindo recursos on-premises por soluções gerenciadas em nuvem.



2\. Descrição Geral do Projeto



O projeto foi estruturado em três etapas, cada uma focada na implementação de um serviço AWS específico, selecionado com base nos seguintes critérios:



Redução de custos operacionais



Facilidade de gerenciamento



Alta disponibilidade



Escalabilidade sob demanda



Aderência às boas práticas de arquitetura em nuvem



Cada etapa contempla:



Objetivo do serviço



Caso de uso



Benefícios técnicos e financeiros



3\. Etapas do Projeto

🔹 Etapa 1 – Amazon EC2 (Elastic Compute Cloud)



Nome do serviço: Amazon EC2

Foco: Hospedagem de aplicações e servidores virtuais

Caso de uso: Migração de servidores físicos para a nuvem



Descrição:

A primeira etapa consistiu na migração dos servidores físicos da empresa para instâncias EC2. Foram configuradas instâncias do tipo t3.medium, adequadas ao perfil de carga da aplicação corporativa interna.



A escolha do EC2 permitiu:



Eliminar custos com manutenção de hardware



Reduzir gastos com energia elétrica e refrigeração



Ajustar capacidade computacional sob demanda



Resultados esperados:



Redução de custos com infraestrutura física



Maior flexibilidade na gestão dos servidores



Melhoria na disponibilidade dos sistemas



🔹 Etapa 2 – Amazon S3 (Simple Storage Service)



Nome do serviço: Amazon S3

Foco: Armazenamento de dados escalável e seguro

Caso de uso: Centralização e backup de arquivos corporativos



Descrição:

Na segunda etapa, foi implementado o Amazon S3 para armazenamento de documentos, backups e arquivos operacionais da empresa.



Foram configuradas:



Políticas de versionamento



Criptografia de dados em repouso



Ciclo de vida para migração automática de arquivos antigos para camadas mais econômicas (S3 Glacier)



Resultados esperados:



Redução de custos com servidores de arquivos locais



Maior durabilidade e segurança dos dados



Escalabilidade ilimitada sem aumento proporcional de custos



🔹 Etapa 3 – AWS Lambda



Nome do serviço: AWS Lambda

Foco: Execução de código sem gerenciamento de servidores

Caso de uso: Automação de processos internos e rotinas administrativas



Descrição:

A terceira etapa utilizou o AWS Lambda para automatizar tarefas recorrentes, como:



Processamento de arquivos enviados ao S3



Geração automática de relatórios



Execução de rotinas programadas (cron jobs)



O modelo serverless eliminou a necessidade de servidores dedicados para tarefas simples e intermitentes.



Resultados esperados:



Pagamento apenas pelo tempo de execução



Redução significativa de custos operacionais



Maior agilidade no desenvolvimento de soluções



4\. Arquitetura da Solução



Resumo da Arquitetura Implementada:



Usuários acessam aplicações hospedadas no Amazon EC2



Dados são armazenados de forma segura no Amazon S3



Processos automatizados são executados via AWS Lambda



Comunicação integrada entre os serviços AWS



Infraestrutura baseada em boas práticas de segurança e escalabilidade



5\. Benefícios Alcançados



✅ Redução imediata de custos operacionais



✅ Eliminação de infraestrutura física local



✅ Aumento da disponibilidade dos sistemas



✅ Escalabilidade automática conforme demanda



✅ Maior segurança e confiabilidade dos dados



✅ Facilidade de manutenção e expansão futura



6\. Conclusão



A implementação dos serviços AWS na Abstergo Industries demonstrou-se altamente eficiente e alinhada às necessidades estratégicas da empresa.



A adoção do Amazon EC2, Amazon S3 e AWS Lambda proporcionou uma infraestrutura moderna, escalável e econômica, reduzindo custos e aumentando a produtividade da equipe de TI.



Recomenda-se a continuidade da utilização dos serviços implementados, bem como a avaliação de novas soluções AWS, como Amazon RDS, CloudWatch e IAM, para aprimorar ainda mais a governança e o monitoramento da infraestrutura.



7\. Anexos



Diagrama de arquitetura (opcional – pode ser feito no Draw.io ou Lucidchart)



Prints do console AWS



Documentação oficial dos serviços utilizados:



Amazon EC2



Amazon S3



AWS Lambda





Assinatura do Responsável pelo Projeto:



Douglas Nunes Ferrari

Analista de Projetos e Tecnologia

Especialista em Soluções em Nuvem

