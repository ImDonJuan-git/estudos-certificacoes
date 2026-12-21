# AWS Certified Security, Specialty (SCS-C03)

Fontes, nesta ordem de prioridade:
1. Guia oficial do exame SCS-C03 (tarefas e habilidades de cada domínio), a partir da página da certificação: https://aws.amazon.com/certification/certified-security-specialty/
2. Documentação oficial da AWS de cada serviço (docs.aws.amazon.com): guia do usuário, capítulo de segurança, boas práticas e FAQ. Todo número, limite e regra das aulas precisa estar confirmado aqui.
3. Complemento: resumos de revisão em https://jhermesn.dev/easyreview/pt-br/scs-c03/<slug do tópico>, usados só para achar pegadinhas e conferir lacunas. A coluna "Tópicos" lista os slugs. Fato que aparece só lá não entra sem confirmação na documentação oficial.

Prova: 65 questões (50 pontuadas, 15 não pontuadas), múltipla escolha ou múltipla resposta, 170 min, nota de corte 750 (escala 100 a 1000), US$ 300.
Aviso: a prova em português (Brasil) será aposentada depois de 31/12/2026. Quem for fazer depois disso faz em inglês.

Cada linha é uma aula (`lesson.html`) e depois um vídeo (`video.mp4`). A ordem da tabela é a ordem de produção.

## Domínio 1: Detecção (16%)

| # | Aula | Conceito central | Tópicos (slugs) |
|---|------|------------------|-----------------|
| 1.1 | Monitorar e alertar | CloudWatch (métricas, alarmes, alarmes compostos), health checks, agregar eventos entre contas e Regiões | cloudwatch, observability-strategy, eventbridge, sns, route53 |
| 1.2 | Achados de ameaça: GuardDuty, Macie e Security Hub | fontes de dados, tipos de achado e severidade, administrador delegado, regras de automação, agregação | guardduty, macie, security-hub |
| 1.3 | Avaliações automáticas: Config, Inspector e State Manager | regras gerenciadas e customizadas, conformance packs, remediação, varredura de vulnerabilidades | config, inspector, systems-manager |
| 1.4 | Fontes de log | CloudTrail, VPC Flow Logs, Route 53 Resolver logs, logs do ALB, S3, WAF, Traffic Mirroring | cloudtrail, vpc, route53, elastic-load-balancing, s3 |
| 1.5 | Configurar logs | trilha da organização, conta de logs dedicada, agente do CloudWatch, grupos de log e retenção, assinaturas | cloudtrail, cloudwatch, firehose |
| 1.6 | Data lake de segurança e análise de logs | Security Lake e OCSF, Athena, Logs Insights, OpenSearch, Managed Grafana | security-lake, athena, opensearch, managed-grafana, quicksight |
| 1.7 | Resolver problemas de monitoramento e log | log que não chega, permissão do agente, criptografia de entrega, validação de digest, lacunas dos Flow Logs | cloudwatch, cloudtrail, vpc, lambda, api-gateway, cloudfront |

## Domínio 2: Resposta a incidentes (14%)

| # | Aula | Conceito central | Tópicos (slugs) |
|---|------|------------------|-----------------|
| 2.1 | Plano de resposta e runbooks | Incident Manager, OpsCenter, runbooks de Automation, Shield Advanced, Session Manager, reduzir o raio de impacto | incident-response, systems-manager, shield, multi-account-strategy |
| 2.2 | Testar o plano e remediar sozinho | Fault Injection Service, Resilience Hub, Step Functions, Application Recovery Controller, Lambda, EventBridge | fis, resilience-hub, step-functions, application-recovery-controller, eventbridge, lambda |
| 2.3 | Forense: guardar evidência e investigar | snapshots, Object Lock, integridade de logs, Detective, causa raiz, CloudTrail Lake | incident-response, detective, cloudtrail, ebs, s3 |
| 2.4 | Conter, erradicar e recuperar | isolar com security group e NACL, revogar credenciais, restaurar do Backup, Vault Lock | incident-response, vpc, backup, iam |

## Domínio 3: Segurança de infraestrutura (18%)

| # | Aula | Conceito central | Tópicos (slugs) |
|---|------|------------------|-----------------|
| 3.1 | Borda: CloudFront e WAF | origin access control, URLs assinadas, regras gerenciadas e por taxa, geografia, CORS | cloudfront, waf, s3 |
| 3.2 | Borda: Shield, Firewall Manager, API Gateway e IoT | proteção contra DDoS, política central, autorização e throttling de API, políticas do IoT Core | shield, firewall-manager, api-gateway, iot-core |
| 3.3 | AMIs e imagens de contêiner endurecidas | EC2 Image Builder, receitas, pipeline de imagem dourada, ECR e varredura | ec2-image-builder, ecr, inspector, ec2 |
| 3.4 | Roles para cargas de trabalho | instance profile, role de execução do Lambda, task role do ECS, Pod Identity no EKS, PassRole | iam, lambda, ecs, eks, ec2 |
| 3.5 | Patches, acesso administrativo e varredura | Patch Manager, janelas de manutenção, Session Manager, EC2 Instance Connect, CodeGuru, Amazon Q Developer | systems-manager, ec2, codeguru, amazon-q, codebuild, codepipeline |
| 3.6 | IA generativa segura | guardrails do Bedrock, OWASP LLM Top 10, governança de dados, RAG seguro, SageMaker AI | bedrock, ai-security-governance, sagemaker-ai |
| 3.7 | Controles de rede | security group, NACL, Network Firewall, regras Suricata, DNS Firewall | vpc, network-firewall, route53, firewall-manager |
| 3.8 | Conectividade híbrida e segmentação | Site-to-Site VPN, Direct Connect e MACsec, Transit Gateway, Client VPN, Verified Access, PrivateLink, Network Access Analyzer | site-to-site-vpn, direct-connect, transit-gateway, client-vpn, verified-access, privatelink |

## Domínio 4: Identidade e gerenciamento de acesso (20%)

| # | Aula | Conceito central | Tópicos (slugs) |
|---|------|------------------|-----------------|
| 4.1 | Identidade de pessoas e aplicações | IAM Identity Center, Cognito (user pool e identity pool), MFA, SAML e OIDC, Directory Service | iam-identity-center, cognito, directory-service, iam |
| 4.2 | Credenciais temporárias | STS, encadeamento de roles, IAM Roles Anywhere, URLs pré-assinadas | iam, s3 |
| 4.3 | Políticas IAM e avaliação | tipos de política, permissions boundary, session policy, ordem de avaliação, privilégio mínimo | iam |
| 4.4 | Acesso entre contas, ABAC e Verified Permissions | resource policy, trust policy, external ID, tags como atributo, Cedar | iam, verified-permissions, resource-access-manager |
| 4.5 | Diagnosticar e corrigir permissões | IAM Access Analyzer, Policy Simulator, last accessed, achados de acesso público e externo | iam, cloudtrail |

## Domínio 5: Proteção de dados (18%)

| # | Aula | Conceito central | Tópicos (slugs) |
|---|------|------------------|-----------------|
| 5.1 | Dados em trânsito | TLS, políticas de listener do ELB, ACM, endpoints de VPC e suas políticas, criptografia entre nós | acm, elastic-load-balancing, privatelink, emr, eks |
| 5.2 | KMS: chaves, políticas e grants | chave gerenciada pelo cliente, criptografia de envelope, contexto de criptografia, rotação, multi-Region | kms |
| 5.3 | Material de chave: importado, CloudHSM e key store externo | chave importada vs gerada pela AWS, custom key store, CloudHSM, Nitro Enclaves | kms, cloudhsm |
| 5.4 | Integridade e retenção | Object Lock, Vault Lock, versionamento, MFA delete, ciclo de vida do S3 e do EFS | s3, efs, fsx-for-lustre, backup |
| 5.5 | Backup, replicação e ransomware | AWS Backup, cofre isolado, cópia entre contas e Regiões, Data Lifecycle Manager, DataSync, DynamoDB PITR | backup, ebs, rds, dynamodb, datasync |
| 5.6 | Segredos, certificados e dados sensíveis | Secrets Manager e rotação, Parameter Store, Private CA, mascarar dados em logs e SNS | secrets-manager, acm, private-ca, macie, sns |

## Domínio 6: Fundamentos de segurança e governança (14%)

| # | Aula | Conceito central | Tópicos (slugs) |
|---|------|------------------|-----------------|
| 6.1 | Organizations e Control Tower | contas, OUs, landing zone, Account Factory, controles | organizations, control-tower, multi-account-strategy |
| 6.2 | SCP, RCP, políticas declarativas e usuário raiz | barreiras de permissão da organização, administrador delegado, MFA e acesso centralizado do root, break-glass | organizations, iam |
| 6.3 | Infraestrutura como código segura | CloudFormation StackSets, CloudFormation Guard, hooks, drift, tags | cloudformation, sdks |
| 6.4 | Centralizar e compartilhar | Firewall Manager, RAM, Service Catalog, políticas centrais | firewall-manager, resource-access-manager, service-catalog |
| 6.5 | Conformidade e evidências | Config e Security Hub para conformidade, Audit Manager, Artifact, Well-Architected Tool, Trusted Advisor | config, audit-manager, artifact, well-architected, trusted-advisor |
