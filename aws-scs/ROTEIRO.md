# AWS Certified Security, Specialty (SCS-C03)

Ordem e numeração: as do guia de estudos do Juan (cópia local, fora do repositório: `D:\claude_code\lessons\_video-tools\guia-scs-c03.md`). Cada aula tem o mesmo número da subseção do guia, porque os simulados seguem essa ordem. A coluna "Linhas" diz onde está a subseção no guia. As "Pegadinhas" de cada domínio entram nas aulas a que se referem; os laboratórios práticos do guia não viram aula.

Fontes, nesta ordem de prioridade:
1. A subseção do guia (roteiro do que a aula cobre) e a tabela "Skills do edital" do domínio.
2. Guia oficial do exame SCS-C03: https://docs.aws.amazon.com/aws-certification/latest/security-specialty-03/security-specialty-03.html
3. Documentação oficial da AWS (docs.aws.amazon.com). Todo número, limite e regra das aulas precisa estar confirmado aqui; se o guia disser algo diferente da documentação, vale a documentação e a aula avisa.
4. Complemento: resumos de revisão em https://jhermesn.dev/easyreview/pt-br/scs-c03/, só para achar pegadinhas e lacunas.

Prova: 65 questões (50 pontuadas), 170 min, nota de corte 750 (escala 100 a 1000). Tipos: escolha única, múltipla resposta, ordenação e correspondência. Português só até 31/12/2026.


## Domínio 1: Detecção (16%)

| # | Aula | Pasta | Linhas do guia |
|---|---|---|---|
| 1.1 | Amazon GuardDuty: detecção de ameaças | 1-1-guardduty-deteccao-ameacas | 224-275 |
| 1.2 | AWS Security Hub e Security Hub CSPM | 1-2-security-hub-security-hub | 276-318 |
| 1.3 | Amazon Detective | 1-3-detective | 319-332 |
| 1.4 | Amazon Inspector | 1-4-inspector | 333-351 |
| 1.5 | Amazon CloudWatch e EventBridge: métricas, logs e alertas | 1-5-cloudwatch-eventbridge-metricas-logs | 352-423 |
| 1.6 | Troubleshooting de logs (Task 1.3) | 1-6-troubleshooting-logs | 424-447 |
| 1.7 | Analisar, parsear e correlacionar logs | 1-7-analisar-parsear-correlacionar-logs | 448-483 |
| 1.8 | Amazon Athena | 1-8-athena | 484-491 |
| 1.9 | AWS CloudTrail: a trilha de auditoria | 1-9-cloudtrail-trilha-auditoria | 492-543 |
| 1.10 | Amazon Macie: dados sensíveis no S3 | 1-10-macie-dados-sensiveis-s3 | 544-562 |
| 1.11 | S3 Event Notifications | 1-11-s3-event-notifications | 563-568 |
| 1.12 | VPC Flow Logs, Traffic Mirroring e Network Access Analyzer | 1-12-vpc-flow-logs-traffic | 569-593 |
| 1.13 | Route 53 (logs de DNS) e OpenSearch | 1-13-route-53-opensearch | 594-611 |
| 1.14 | Fontes de log por camada | 1-14-fontes-log-camada | 612-637 |
| 1.15 | Amazon Security Lake e OCSF | 1-15-security-lake-ocsf | 638-651 |
| 1.16 | Avaliações automáticas e regulares (skill 1.1.5) | 1-16-avaliacoes-automaticas-regulares | 652-661 |
| 1.17 | Fluxo de detecção e escolha da fonte | 1-17-fluxo-deteccao-escolha-fonte | 662-685 |
| 1.18 | Outras fontes e ferramentas | 1-18-outras-fontes-ferramentas | 686-692 |
| 1.19 | Cobertura multi-conta e regional (simulados) | 1-19-cobertura-multi-conta-regional | 693-700 |

## Domínio 2: Resposta a Incidentes (14%)

| # | Aula | Pasta | Linhas do guia |
|---|---|---|---|
| 2.1 | O ciclo de resposta a incidentes | 2-1-ciclo-resposta-incidentes | 762-785 |
| 2.2 | Pentest e simulação de DDoS | 2-2-pentest-simulacao-ddos | 786-796 |
| 2.3 | Recursos comprometidos: playbooks por cenário (skill 2.2.4) | 2-3-recursos-comprometidos-playbooks-cenario | 797-853 |
| 2.4 | EC2 key pairs e acesso perdido | 2-4-ec2-key-pairs-acesso | 854-883 |
| 2.5 | EC2Rescue e AWS Abuse Report | 2-5-ec2rescue-abuse-report | 884-894 |
| 2.6 | AWS Systems Manager (SSM) | 2-6-systems-manager | 895-924 |
| 2.7 | Preparação (skill 2.1.2) | 2-7-preparacao | 925-953 |
| 2.8 | Capturar evidências (skill 2.2.1) | 2-8-capturar-evidencias | 954-969 |
| 2.9 | Planos, runbooks e playbooks (skill 2.1.1) | 2-9-planos-runbooks-playbooks | 970-984 |
| 2.10 | Testar o plano (skill 2.1.3) | 2-10-testar-plano | 985-999 |
| 2.11 | Remediação automática (skill 2.1.4) | 2-11-remediacao-automatica | 1000-1023 |
| 2.12 | Investigar e correlacionar (skills 2.2.2, 2.2.3, 2.2.5) | 2-12-investigar-correlacionar | 1024-1033 |
| 2.13 | Disaster Recovery: RTO, RPO e as 4 estratégias | 2-13-disaster-recovery-rto-rpo | 1034-1048 |
| 2.14 | FIS e Amazon Application Recovery Controller (ARC) | 2-14-fis-application-recovery-controller | 1049-1058 |
| 2.15 | GuardDuty Malware Protection | 2-15-guardduty-malware-protection | 1059-1065 |
| 2.16 | Contenção, credenciais e automação: detalhes dos simulados | 2-16-contencao-credenciais-automacao-detalhes | 1066-1089 |

## Domínio 3: Segurança de Infraestrutura (18%)

| # | Aula | Pasta | Linhas do guia |
|---|---|---|---|
| 3.1 | Rede: conectividade híbrida (skills 3.3.2 e 3.3.3) | 3-1-rede-conectividade-hibrida | 1155-1194 |
| 3.2 | Rede: controles de tráfego (skill 3.3.1) | 3-2-rede-controles-trafego | 1195-1275 |
| 3.3 | Rede: segmentação e acesso desnecessário (skills 3.3.4 e 3.3.5) | 3-3-rede-segmentacao-acesso-desnecessario | 1276-1292 |
| 3.4 | Borda: Amazon CloudFront | 3-4-borda-cloudfront | 1293-1319 |
| 3.5 | Borda: AWS WAF | 3-5-borda-waf | 1320-1368 |
| 3.6 | Borda: outras proteções | 3-6-borda-outras-protecoes | 1369-1391 |
| 3.7 | Computação: imagens endurecidas (skill 3.2.1) | 3-7-computacao-imagens-endurecidas | 1392-1400 |
| 3.8 | Computação: identidades de workload (skill 3.2.2) | 3-8-computacao-identidades-workload | 1401-1419 |
| 3.9 | Computação: vulnerabilidades e patches (skills 3.2.3 e 3.2.4) | 3-9-computacao-vulnerabilidades-patches | 1420-1448 |
| 3.10 | Computação: acesso administrativo (skill 3.2.5) | 3-10-computacao-acesso-administrativo | 1449-1465 |
| 3.11 | Computação: segurança no pipeline (skill 3.2.6) | 3-11-computacao-seguranca-pipeline | 1466-1487 |
| 3.12 | Computação: aplicações de IA generativa (skill 3.2.7) | 3-12-computacao-aplicacoes-ia-generativa | 1488-1522 |
| 3.13 | Zero Trust e conexões de banco (JDBC/ODBC) | 3-13-zero-trust-conexoes-banco | 1523-1530 |

## Domínio 4: Identity and Access Management (20%)

| # | Aula | Pasta | Linhas do guia |
|---|---|---|---|
| 4.1 | Tipos de política | 4-1-tipos-politica | 1603-1624 |
| 4.2 | Elementos e condições que caem | 4-2-elementos-condicoes-que-caem | 1625-1697 |
| 4.3 | Lógica de avaliação de políticas | 4-3-logica-avaliacao-politicas | 1698-1729 |
| 4.4 | Autorização (skills 4.2.1 a 4.2.3) | 4-4-autorizacao | 1730-1791 |
| 4.5 | Analisar e corrigir permissões (skills 4.2.4 e 4.2.5) | 4-5-analisar-corrigir-permissoes | 1792-1825 |
| 4.6 | Credenciais temporárias (skill 4.1.2) | 4-6-credenciais-temporarias | 1826-1868 |
| 4.7 | Autenticação de aplicações e clientes | 4-7-autenticacao-aplicacoes-clientes | 1869-1903 |
| 4.8 | Autenticação de humanos (skill 4.1.1) | 4-8-autenticacao-humanos | 1904-1972 |
| 4.9 | Troubleshooting de autenticação (skill 4.1.3) | 4-9-troubleshooting-autenticacao | 1973-1986 |
| 4.10 | Acesso a dados: RDS Proxy, Transfer Family, Lake Formation e Data API | 4-10-acesso-dados-rds-proxy | 1987-2016 |

## Domínio 5: Proteção de Dados (18%)

| # | Aula | Pasta | Linhas do guia |
|---|---|---|---|
| 5.1 | Criptografia em repouso: server-side vs client-side (S3, EBS, RDS) | 5-1-criptografia-repouso-server-side | 2077-2139 |
| 5.2 | AWS CloudHSM | 5-2-cloudhsm | 2140-2160 |
| 5.3 | AWS KMS em profundidade (skill 5.2.1 e 5.3.5) | 5-3-kms-profundidade | 2161-2242 |
| 5.4 | Chaves e certificados em várias regiões (skill 5.3.5) | 5-4-chaves-certificados-varias-regioes | 2243-2250 |
| 5.5 | Material de chave importado e XKS (skills 5.3.2 e 5.3.3) | 5-5-material-chave-importado-xks | 2251-2268 |
| 5.6 | Segredos e credenciais (skill 5.3.1) | 5-6-segredos-credenciais | 2269-2300 |
| 5.7 | Integridade dos dados (skill 5.2.2) | 5-7-integridade-dados | 2301-2332 |
| 5.8 | Ciclo de vida, retenção e backup (skills 5.2.3 e 5.2.4) | 5-8-ciclo-vida-retencao-backup | 2333-2393 |
| 5.9 | Criptografia em trânsito (skill 5.1.1) | 5-9-criptografia-transito | 2394-2449 |
| 5.10 | Acesso privado (skill 5.1.2) | 5-10-acesso-privado | 2450-2458 |
| 5.11 | Criptografia entre recursos (skill 5.1.3) | 5-11-criptografia-entre-recursos | 2459-2474 |
| 5.12 | Mascarar dados sensíveis (skill 5.3.4) | 5-12-mascarar-dados-sensiveis | 2475-2484 |

## Domínio 6: Fundamentos de Segurança e Governança (14%)

| # | Aula | Pasta | Linhas do guia |
|---|---|---|---|
| 6.1 | AWS Organizations (skill 6.1.1) | 6-1-organizations | 2552-2581 |
| 6.2 | SCPs, RCPs e declarative policies (skill 6.1.3) | 6-2-scps-rcps-declarative-policies | 2582-2618 |
| 6.3 | Tags (skill 6.2.2) | 6-3-tags | 2619-2631 |
| 6.4 | AWS Control Tower (skill 6.1.2) | 6-4-control-tower | 2632-2657 |
| 6.5 | Avaliar conformidade (skill 6.3.1) | 6-5-avaliar-conformidade | 2658-2696 |
| 6.6 | Boas práticas de arquitetura (skill 6.3.3) | 6-6-boas-praticas-arquitetura | 2697-2712 |
| 6.7 | Custo vs segurança | 6-7-custo-vs-seguranca | 2713-2729 |
| 6.8 | Evidências e auditoria (skill 6.3.2) | 6-8-evidencias-auditoria | 2730-2753 |
| 6.9 | Infraestrutura como código (skill 6.2.1) | 6-9-infraestrutura-como-codigo | 2754-2779 |
| 6.10 | Políticas centrais e compartilhamento (skills 6.2.3 e 6.2.4) | 6-10-politicas-centrais-compartilhamento | 2780-2805 |
| 6.11 | Modelo de responsabilidade compartilhada | 6-11-modelo-responsabilidade-compartilhada | 2806-2825 |
| 6.12 | Administrador delegado (skill 6.1.4) | 6-12-administrador-delegado | 2826-2833 |
| 6.13 | Credenciais root (skill 6.1.5) | 6-13-credenciais-root | 2834-2847 |
| 6B | Outros serviços | 6b-outros-servicos | 2848-2877 |
