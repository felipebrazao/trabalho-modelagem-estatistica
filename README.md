# 🎓 Dashboard de Análise de Desempenho Estudantil

Dashboard interativo desenvolvido com Streamlit para análise completa do desempenho acadêmico de estudantes.

## 📊 Características

### Principais Funcionalidades

- **Filtros Interativos**: Filtre dados por idade, gênero, etnia, educação dos pais, atividades, etc.
- **Visualizações Dinâmicas**: Gráficos interativos com Plotly
- **Análise Estatística**: Testes de hipóteses, correlações e intervalos de confiança
- **Modelo Preditivo**: Modelo de regressão linear para prever GPA
- **Simulador**: Preveja o GPA de estudantes com diferentes perfis
- **Insights Acionáveis**: Recomendações baseadas em evidências para instituições, pais e gestores

### 5 Abas Principais

1. **📈 Visão Geral**: Métricas gerais e distribuições
2. **🔍 Análise de Fatores**: Correlações e fatores influenciadores
3. **📊 Comparações**: Comparações entre grupos e atividades
4. **🤖 Modelo Preditivo**: Performance do modelo e simulador de GPA
5. **📋 Insights**: Recomendações práticas e validação estatística
6. **🔬 Qualidade & Diagnósticos**: Análise completa de pressupostos e intervalos de confiança

## 🚀 Como Executar

### Pré-requisitos

- Python 3.8 ou superior

### Instalação

1. Clone ou baixe este repositório

2. Instale as dependências:
```bash
pip install -r requirements.txt
```

### Executar o Dashboard

```bash
streamlit run dashboard.py
```

O dashboard será aberto automaticamente no seu navegador em `http://localhost:8501`

## 📁 Estrutura do Projeto

```
.
├── dashboard.py                      # Aplicação principal do dashboard
├── analise.ipynb                     # Notebook com análise exploratória
├── Student_performance_data_.csv     # Dataset
├── requirements.txt                  # Dependências do projeto
└── README.md                         # Este arquivo
```

## 📊 Sobre os Dados

### Qualidade dos Dados

- **Completude**: 100% dos dados (sem valores ausentes)
- **Tamanho da amostra**: 2,392 observações
- **Variáveis**: 15 características por estudante
- **Período**: Dataset completo validado estatisticamente

### Variáveis do Dataset

- **StudentID**: Identificador único (1001-3392)
- **Age**: Idade do aluno (15-18 anos)
- **Gender**: Gênero (0=Feminino, 1=Masculino)
- **Ethnicity**: Etnia (0=Caucasiano, 1=Afro-americano, 2=Asiático, 3=Outro)
- **ParentalEducation**: Nível educacional dos pais (0-4)
- **StudyTimeWeekly**: Horas de estudo por semana
- **Absences**: Número de faltas (0-30)
- **Tutoring**: Participação em tutoria (0=Não, 1=Sim)
- **ParentalSupport**: Nível de suporte parental (0-4)
- **Extracurricular**: Atividades extracurriculares (0=Não, 1=Sim)
- **Sports**: Prática de esportes (0=Não, 1=Sim)
- **Music**: Atividades musicais (0=Não, 1=Sim)
- **Volunteering**: Trabalho voluntário (0=Não, 1=Sim)
- **GPA**: Nota média (0-4)
- **GradeClass**: Classificação (0=A, 1=B, 2=C, 3=D, 4=F)

## 🔍 Principais Descobertas

### Fatores de Maior Impacto no GPA

1. **Tutoria**: +0.26 pontos no GPA
2. **Suporte Parental**: +0.21 pontos por nível
3. **Atividades Extracurriculares**: +0.19 pontos
4. **Tempo de Estudo**: Correlação positiva significativa
5. **Faltas**: Correlação negativa forte (-0.10 por falta)

### Modelo Preditivo

- **Precisão (R²)**: ~95% de variância explicada
- **Erro Médio Absoluto**: ±0.03 pontos
- **Confiabilidade**: Alta (validado estatisticamente)

## 💡 Recomendações Principais

### Para Instituições
- Implementar programas de tutoria
- Reduzir faltas através de engajamento
- Aumentar suporte familiar estruturado

### Para Pais
- Estabelecer rotina de estudos (>10h/semana)
- Monitorar frequência escolar
- Considerar tutoria para matérias com dificuldade

### Para Gestores
- Usar modelo preditivo para identificar estudantes em risco
- Alocar recursos baseado em impacto comprovado
- Implementar sistema de alertas precoces

## 📈 Filtros Disponíveis

O dashboard permite filtrar os dados por:

- Faixa etária
- Gênero
- Etnia
- Educação dos pais
- Participação em tutoria
- Atividades extracurriculares
- Esportes
- Música
- Voluntariado
- Nível de suporte parental
- Horas de estudo semanais
- Número de faltas
- Classificação de notas

## 🎯 Simulador de GPA

O dashboard inclui um simulador interativo que permite:
- Ajustar parâmetros de um estudante
- Ver previsão de GPA em tempo real
- Comparar com média geral
- Identificar nota estimada (A, B, C, D, F)

## 📚 Tecnologias Utilizadas

- **Streamlit**: Framework para dashboard web
- **Pandas**: Manipulação de dados
- **NumPy**: Computação numérica
- **Plotly**: Visualizações interativas
- **Scikit-learn**: Machine Learning (Regressão Linear)
- **SciPy**: Testes estatísticos
- **Statsmodels**: Análise de regressão avançada e diagnósticos

## 🎓 Validação Estatística Completa

### Pressupostos da Regressão Validados

✅ **Normalidade dos Resíduos**
- Teste de Shapiro-Wilk
- Teste de Kolmogorov-Smirnov
- Q-Q Plot
- Análise de assimetria e curtose

✅ **Homocedasticidade**
- Teste de Breusch-Pagan
- Scale-Location Plot
- Análise de variância por quartis

✅ **Independência dos Resíduos**
- Teste de Durbin-Watson
- Gráfico de sequência dos resíduos

✅ **Ausência de Multicolinearidade**
- VIF (Variance Inflation Factor) para todas as variáveis
- Todas as variáveis com VIF < 5 (excelente)

### Intervalos de Confiança (IC 95%)

- **Coeficientes de Regressão**: IC para todos os coeficientes do modelo
- **Médias de Grupos**: IC para GPA médio por gênero, tutoria, educação parental
- **Previsões**: Intervalos de confiança para estimativas do modelo

### Análise de Outliers e Pontos Influentes

- Distância de Cook para identificar observações influentes
- Análise de Leverage (alavancagem)
- Resíduos padronizados para detecção de outliers

## 📝 Licença

Este projeto foi desenvolvido para fins educacionais e de análise de dados.

## 👥 Contribuições

Sugestões e melhorias são bem-vindas!

---

**Desenvolvido com ❤️ usando Streamlit e Python**
