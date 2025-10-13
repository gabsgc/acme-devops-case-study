# 🧩 DevOps Practices – ACME Case Study

This document describes a set of **technical DevOps practices** proposed for ACME’s transformation journey, focusing on automation, reliability, security, and cultural maturity.  

## 🏗️ 1. Infraestrutura como Código (Infrastructure as Code – IaC)
**Tipo de Prática:** Técnica  

### 🎯 Racional
A ACME enfrenta desafios na gestão eficiente de sua infraestrutura heterogênea, composta por sistemas legados e tecnologias emergentes. Implementar o IaC pode proporcionar um gerenciamento mais eficaz e sistemático da infraestrutura, ajudando a ACME a superar esses desafios.

### 🌟 Benefícios
- Automação do provisionamento e configuração de servidores  
- Economia de tempo e redução de custos operacionais  
- Infraestrutura mais previsível, confiável e versionável  
- Melhoria da colaboração entre equipes de desenvolvimento e operações  

### 🖥️ Exemplos de Tecnologia
- **Terraform:** Define e provisiona infraestrutura usando uma linguagem declarativa simples  
- **Ansible:** Automação de TI, provisionamento, configuração de sistemas e orquestração  
- **Chef:** Gerencia infraestrutura como código por meio de *cookbooks* e *recipes* versionados  

### 💬 Observações Adicionais
A transição exigirá investimento inicial em treinamento e adaptação a novas ferramentas, mas trará ganhos significativos em eficiência, governança e confiabilidade no longo prazo.

## 🔁 2. Automação de Testes e Integração Contínua (Continuous Integration – CI)
**Tipo de Prática:** Técnica  

### 🎯 Racional
Os processos manuais e lentos da ACME prejudicam a agilidade e aumentam o tempo de entrega. A adoção de CI e automação de testes permitirá identificar erros precocemente, reduzir o tempo de feedback e aumentar a qualidade das entregas, integrando continuamente cada alteração de código ao pipeline de validação.

### 🌟 Benefícios
- Identificação antecipada de falhas  
- Redução de retrabalho e tempo de correção de bugs  
- Maior estabilidade e previsibilidade das entregas  
- Colaboração e padronização entre times de Dev e Ops  

###  🖥️ Exemplos de Tecnologia
- **Jenkins:** Builds automatizados, execução de testes e integração com SonarQube  
- **GitHub Actions:** Fluxos de validação pós-commit e testes automatizados integrados ao repositório  
- **Azure DevOps:** CI/CD integrado à IaC, com auditoria e rastreabilidade de deploys 

## 🚀 3. Entrega Contínua (Continuous Delivery – CD)
**Tipo de Prática:** Técnica  

### 🎯 Racional
Os processos de implantação manuais da ACME são lentos e suscetíveis a falhas, especialmente em períodos críticos como o Natal. A Entrega Contínua permitirá implantações automatizadas e previsíveis, reduzindo o tempo entre o desenvolvimento e a entrega de valor ao cliente.

### 🌟 Benefícios
- Redução de riscos e falhas em deploys  
- Maior velocidade e qualidade nas entregas  
- Diminuição da dependência de tarefas manuais  
- Criação de *gates* automatizados para validação de qualidade e segurança  

###  🖥️ Exemplos de Tecnologia
- **Jenkins:** Pipelines de build, teste e deploy automatizados  
- **GitHub Actions:** Aprovações de ambiente e deploys condicionais  
- **ArgoCD / Spinnaker:** Gerenciamento de releases e deploys progressivos (blue/green, canary)  

## 📊 4. Monitoramento e Observabilidade (Monitoring & Observability)
**Tipo de Prática:** Técnica  

### 🎯 Racional
Durante o último pico de vendas, a ACME enfrentou falhas e lentidão no e-commerce sem identificar rapidamente as causas. O monitoramento e observabilidade permitem mapear fluxos críticos, detectar falhas antes do impacto e compreender o comportamento sistêmico das aplicações.

### 🌟 Benefícios
- Redução do **MTTR (Mean Time to Recovery)**  
- Diagnóstico rápido de falhas e gargalos  
- Aumento da confiabilidade e proatividade operacional  
- Base para decisões técnicas e de negócio orientadas por dados  

### 🖥️ Exemplos de Tecnologia
- **Elastic Stack (ELK):** Coleta e busca de logs, eventos e métricas  
- **Jaeger:** Rastreamento distribuído entre microsserviços (latência e dependências)  
- **Grafana:** Visualização, correlação de métricas e alertas integrados (Slack/Teams)  

## 🛡️ 5. DevSecOps
**Tipo de Prática:** Técnica  

### 🎯 Racional
Após o vazamento de dados de cartões de crédito, a ACME precisa incorporar segurança desde o início do ciclo de desenvolvimento. A prática de **DevSecOps** visa garantir a Confidencialidade, Integridade e Disponibilidade (CID) dos dados, com verificações automatizadas, segurança de containers e gestão de identidades e segredos.

### 🌟 Benefícios
- Detecção precoce de vulnerabilidades  
- Conformidade com **LGPD**, **Bacen** e políticas de governança  
- Auditoria de alterações e rastreabilidade de versões  
- Cultura colaborativa entre Dev, Sec e Ops  

### 🖥️ Exemplos de Tecnologia
- **GitHub Actions:** Execução de *security checks* pós-commit  
- **SonarQube / CodeQL:** Análise de código e más práticas  
- **Trivy / Snyk:** Verificação de dependências vulneráveis  
- **Falco:** Monitoramento de comportamentos suspeitos em containers  
- **in-toto / Kubescape:** Garantia de integridade e conformidade de clusters  
- **IAM (Cloud Provider):** Gestão de identidade, acesso e segredos  

## ⚡ 6. Engenharia do Caos (Chaos Engineering)
**Tipo de Prática:** Técnica  

### 🎯 Racional
Durante o Natal, a ACME não conseguiu lidar com o pico de vendas, resultando em atrasos e perdas financeiras. A Engenharia do Caos permite identificar fragilidades e testar a resiliência do sistema por meio de experimentos controlados, melhorando disponibilidade, confiabilidade e confiança técnica.

### 🌟 Benefícios
- Antecipação de falhas em períodos críticos  
- Validação de estratégias de failover e balanceamento  
- Identificação de anomalias e falhas de segurança  
- Cultura proativa, com incidentes tratados como aprendizado  

### 🖥️ Exemplos de Tecnologia
- **Gremlin:** Testes de falha com foco em segurança e integração com observabilidade  
- **Steadybit:** Automação de experimentos e relatórios de valor de negócio  
- **Chaos Mesh:** Orquestração de falhas complexas em Kubernetes  
- **Chaos Blade:** Testes em nível de sistema e infraestrutura  

## Conclusão
As práticas descritas representam um **roadmap estratégico de evolução DevOps** para a ACME, integrando automação, segurança, confiabilidade e cultura. A adoção dessas práticas deve ser gradual, priorizando capacitação, integração entre times e evolução contínua das métricas de desempenho e resiliência.

### ✍️ Autor
**Gabriela Garcia**  
Estudo desenvolvido no contexto da disciplina **Cultura e Práticas DevOps – Pós-graduação em Arquitetura de Software Distribuído, PUC Minas**  
