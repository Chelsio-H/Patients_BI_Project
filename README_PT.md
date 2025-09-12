# Dashboard de Análise de Pacientes em Saúde

## 🏥 Visão Geral do Projeto

Uma solução abrangente de análise de dados de saúde que transforma dados brutos de pacientes de múltiplas fontes em insights acionáveis através de dashboards interativos do Power BI. Este projeto demonstra modelagem avançada de dados, processos de ETL e capacidades de business intelligence específicas para área da saúde.

## 📊 Funcionalidades Principais

### Integração e Processamento de Dados
- **Integração Multi-fonte**: Combina perfeitamente dados de pacientes internados e ambulatoriais de arquivos CSV separados
- **Pipeline ETL Automatizado**: Transformações personalizadas do Power Query para limpeza e padronização de dados
- **Processamento Dinâmico de Arquivos**: Consultas parametrizadas que processam automaticamente novos arquivos de dados
- **Garantia de Qualidade dos Dados**: Procedimentos robustos de tratamento de erros e validação de dados

### Capacidades Analíticas Avançadas
- **Análise de Fluxo de Pacientes**: Acompanha jornadas de pacientes entre configurações hospitalares e ambulatoriais
- **Mapeamento de Especialidades**: Tabelas de mapeamento personalizadas para categorização de especialidades médicas
- **Inteligência Temporal**: Tabelas de datas integradas para análise temporal e tendências
- **Métodos de Cálculo**: Framework flexível de cálculos para várias métricas de saúde

### Visualização Profissional
- **Tema Personalizado para Saúde**: Paleta de cores e estilização desenvolvida especificamente para profissionais de saúde
- **Dashboards Interativos**: Filtragem dinâmica e interações entre visualizações
- **Design Responsivo**: Layouts otimizados para diferentes tamanhos de tela e dispositivos
- **Acessibilidade**: Esquemas de cores e razões de contraste compatíveis com padrões de saúde

## 🛠️ Stack Técnico

### Processamento de Dados
- **Power Query (Linguagem M)**: Transformação e limpeza avançada de dados
- **DAX (Data Analysis Expressions)**: Cálculos e medidas complexas
- **Modelagem de Dados Power BI**: Implementação de esquema estrela com relacionamentos otimizados

### Arquitetura de Arquivos
- **Modelo Semântico**: Modelo de dados estruturado com relacionamentos e hierarquias
- **Camada de Relatório**: Camada de apresentação com visualizações interativas
- **Sistema de Temas**: Estilização baseada em JSON personalizada para branding consistente

### Fontes de Dados
- **Dados de Pacientes Internados**: Estrutura CSV de 9 colunas com registros abrangentes de pacientes
- **Dados de Pacientes Ambulatoriais**: Estrutura CSV de 7 colunas com informações de cuidados ambulatoriais
- **Tabelas de Referência**: Mapeamentos de especialidades e definições de métodos de cálculo

## 📁 Estrutura do Projeto

```
Patients Analysis/
├── Patients.pbip                      # Arquivo principal do projeto Power BI
├── Healthcare_Theme.json             # Tema personalizado para área da saúde
├── Patients.pdf                      # Documentação/exportação do projeto
├── Patients.Report/                  # Definições e layout do relatório
│   └── definition/
│       ├── report.json               # Configuração do relatório
│       └── version.json              # Controle de versão
├── Patients.SemanticModel/           # Modelo de dados e transformações
│   ├── definition/
│   │   ├── database.tmdl             # Configuração do banco de dados
│   │   ├── expressions.tmdl          # Expressões do Power Query
│   │   ├── model.tmdl                # Estrutura do modelo de dados
│   │   └── relationships.tmdl        # Relacionamentos entre tabelas
│   └── diagramLayout.json            # Layout do diagrama do modelo
└── .gitignore                        # Exclusões do controle de versão
```

## 💼 Valor de Negócio Entregue

### Insights de Operações de Saúde
- **Análise de Volume de Pacientes**: Acompanha padrões de admissão e utilização de capacidade
- **Desempenho por Especialidade**: Monitora eficiência departamental e resultados de pacientes
- **Alocação de Recursos**: Insights baseados em dados para planejamento de pessoal e equipamentos
- **Relatórios de Conformidade**: Relatórios padronizados para requisitos regulatórios

### Suporte à Decisão
- **Dashboards Executivos**: KPIs de alto nível para liderança em saúde
- **Métricas Operacionais**: Monitoramento em tempo real para gestão do dia a dia
- **Análise de Tendências**: Padrões históricos e insights preditivos
- **Análises Comparativas**: Benchmarking entre especialidades e períodos de tempo

## 🔧 Competências Técnicas Demonstradas

### Engenharia de Dados
- ✅ **Desenvolvimento de Pipeline ETL**: Extração, transformação e carregamento automatizados de dados
- ✅ **Modelagem de Dados**: Modelagem dimensional com tabelas de fatos e dimensões
- ✅ **Otimização de Performance**: Consultas eficientes e estruturas de dados otimizadas
- ✅ **Tratamento de Erros**: Gestão robusta de exceções e validação de dados

### Business Intelligence
- ✅ **Design de Dashboard**: Design de interface centrado no usuário e otimização de UX
- ✅ **Melhores Práticas de Visualização**: Tipos de gráficos apropriados e hierarquia visual
- ✅ **Interatividade**: Filtragem cruzada, drill-down e relatórios dinâmicos
- ✅ **Storytelling**: Narrativas de dados que impulsionam ação empresarial

### Conhecimento do Domínio de Saúde
- ✅ **Padrões de Dados de Saúde**: Compreensão de estruturas de dados médicos
- ✅ **Conformidade de Privacidade**: Design e manuseio de dados consciente de HIPAA/LGPD
- ✅ **Fluxos de Trabalho Clínicos**: Integração com processos operacionais de saúde
- ✅ **Métricas de Performance**: KPIs e benchmarks específicos de saúde

## 🚀 Funcionalidades Avançadas

### Processamento Dinâmico de Dados
- **Consultas Parametrizadas**: Configuração flexível de fonte de dados
- **Detecção Automática de Schema**: Adaptável a estruturas de dados em mudança
- **Processamento de Arquivos em Lote**: Manuseio eficiente de múltiplos arquivos de dados
- **Atualização Incremental**: Atualizações otimizadas de dados para grandes conjuntos de dados

### Tematização Personalizada
- **Consistência de Marca**: Paleta de cores apropriada para área da saúde
- **Estilo Profissional**: Estética limpa e clínica
- **Conformidade de Acessibilidade**: Altas razões de contraste e fontes legíveis
- **Hierarquia Visual**: Arquitetura de informação clara

### Escalabilidade e Manutenção
- **Arquitetura Modular**: Separação de responsabilidades para fácil manutenção
- **Controle de Versão**: Integração Git para desenvolvimento colaborativo
- **Documentação**: Comentários de código e documentação abrangentes
- **Monitoramento de Performance**: Rastreamento de performance integrado

## 📈 Impacto e Resultados

### Eficiência Operacional
- Reduziu tempo de relatórios manuais implementando dashboards automatizados
- Melhorou precisão de dados através de processos ETL padronizados
- Aumentou velocidade de tomada de decisão com análises em tempo real
- Simplificou fluxos de trabalho de relatórios de conformidade

### Melhorias na Qualidade dos Dados
- Implementou regras de validação de dados reduzindo erros através da eliminação do processamento manual
- Criou mapeamento padronizado de especialidades melhorando consistência
- Estabeleceu framework de governança de dados para garantia de qualidade contínua

## 🎯 Melhorias Futuras

### Análises Avançadas
- Integração de machine learning para análises preditivas
- Capacidades de dados de streaming em tempo real
- Modelagem estatística avançada
- Detecção automatizada de anomalias

### Funcionalidade Expandida
- Dashboards otimizados para mobile
- Integração com sistemas de informação hospitalar
- Modelos de predição de resultados de pacientes
- Algoritmos de otimização de recursos

## 👨‍💼 Perfil Profissional

Este projeto demonstra proficiência em:
- **Análise de Saúde**: Compreensão profunda de dados e métricas de saúde
- **Expertise em Power BI**: Desenvolvimento e otimização avançados no Power BI
- **Arquitetura de Dados**: Projetando soluções de dados escaláveis e sustentáveis
- **Business Intelligence**: Criando insights acionáveis a partir de dados complexos
- **Gestão de Projetos**: Entrega de soluções de ponta a ponta

---

*Este projeto demonstra capacidades avançadas de analista de dados em análise de saúde, demonstrando a habilidade de transformar dados médicos complexos em soluções de business intelligence acionáveis que impulsionam excelência operacional e melhoram resultados de pacientes.*

## 📞 Contato
**chelsioh@gmail.com

**Chelsio Mavale** - Analista de Dados  
*Especialista em Análise de Saúde e Business Intelligence*

---

*Construído com Power BI | Projetado para Excelência em Saúde | Otimizado para Performance*
