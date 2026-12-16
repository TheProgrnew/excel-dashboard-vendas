# Excel: Tratamento de Dados e Dashboard de Recursos Humanos

Projeto educacional desenvolvido em Microsoft Excel durante um curso intensivo, com o objetivo de demonstrar, de forma prática, a organização, o tratamento, a análise e a apresentação de dados por meio de um dashboard interativo.

O projeto conduz o estudante desde a entrada de dados brutos até a construção de um painel gerencial de Recursos Humanos, utilizando os recursos nativos do Excel, sem depender de macros VBA.


##obs: use o comando Ctrl + Shift + V para uma leitura melhor do arquivo no vscode.


## Objetivos

- Desenvolver habilidades no tratamento e na organização de bases de dados.
- Aplicar fórmulas, funções, referências de células e recursos de validação.
- Transformar dados brutos em informações úteis para análises gerenciais.
- Construir tabelas dinâmicas, gráficos e filtros interativos.
- Demonstrar competências técnicas em Excel em um projeto de portfólio e de apoio ao aprendizado.

## Etapas do projeto

| Etapa | Descrição |
| --- | --- |
| Entrada de dados | Base inicial com campos separados por vírgulas, contendo informações de pessoal. |
| Tratamento e estruturação | Separação dos campos em colunas, formatação de datas e números, organização em tabelas e padronização das informações. |
| Enriquecimento da base | Organização de nomes completos, identificação de servidores de e-mail e cálculo de idade e ano de nascimento. |
| Simulação salarial | Seleção de setor e percentual para calcular o valor do aumento salarial correspondente. |
| Consolidação | Criação de tabelas dinâmicas para resumir e analisar as informações. |
| Visualização | Construção de um dashboard de RH com gráficos e segmentações de dados. |

## Recursos do Excel

O sumário da planilha organiza uma trilha educacional que abrange:

- Formatação básica, numérica e condicional;
- Preenchimento relâmpago;
- Formatação como tabela e referências estruturadas;
- Fórmulas e funções: `SOMA`, `SUBTOTAL`, `PROCV`, `SE`, `DATADIF`, `ANO` e `TEXTO`;
- Referências absolutas e relativas;
- Validação de dados e listas suspensas;
- Tabelas dinâmicas e segmentações de dados;
- Gráficos de barras, colunas e linhas;
- Atalhos de teclado e navegação entre planilhas.

As funções listadas integram o conteúdo previsto no sumário. Entre as fórmulas efetivamente armazenadas no arquivo estão `DATADIF`, `HOJE`, `ANO`, `TEXTO`, `SUBTOTAL` e `SE`.

## Dashboard de Recursos Humanos

O painel final utiliza três gráficos alimentados pelas tabelas dinâmicas da aba de execução:

| Visualização | Indicador |
| --- | --- |
| Gráfico de barras | Soma dos salários |
| Gráfico de colunas | Contagem de pessoas |
| Gráfico de linhas | Média de idade |

As segmentações por **filial** e **setor** permitem explorar recortes da base. A etapa anterior também inclui controles de simulação de aumento salarial por setor e percentual.

## Estrutura da pasta de trabalho

A pasta de trabalho contém 13 abas, incluindo duas ocultas.

| Aba | Finalidade |
| --- | --- |
| Sumário | Conteúdo programático e atalhos do Excel. |
| Entrada de Dados | Base bruta de informações de RH, com 617 registros. |
| Processamento de Dados até Processamento de Dados (7) | Sete etapas de estruturação, formatação, cálculos e simulação salarial. |
| Execução de Dados | Cinco tabelas dinâmicas utilizadas na consolidação das informações. |
| Dashbord | Painel interativo de Recursos Humanos com três gráficos. |
| Tab1 (oculta) | Base auxiliar de dados de pessoal. |
| Tab2 (oculta) | Base auxiliar de vendas para atividades complementares, com 3.662 registros. |

## Como utilizar

### Requisitos

- Microsoft Excel para desktop, preferencialmente Microsoft 365 ou uma versão recente compatível com tabelas dinâmicas e segmentações de dados.
- Windows recomendado para acompanhar as atividades do curso.

### Passo a passo

1. Baixe ou clone este repositório.
2. Abra o arquivo `Projeto de Planilha e Dashbord.xlsx` no Excel.
3. Acesse a aba **Sumário** para conhecer os tópicos e os atalhos.
4. Examine a entrada de dados e acompanhe as etapas de processamento.
5. Na aba **Processamento de Dados (7)**, selecione um setor e um percentual para explorar a simulação de aumento salarial.
6. Confira as tabelas dinâmicas em **Execução de Dados**.
7. Abra a aba **Dashbord** e explore os gráficos utilizando as segmentações disponíveis.

Se modificar a base, confira se o intervalo de origem inclui os novos registros e utilize **Dados > Atualizar Tudo** para atualizar as tabelas dinâmicas. Verifique se os gráficos refletem os resultados esperados.

## Tecnologias utilizadas

- Microsoft Excel (`.xlsx`)
- Fórmulas e funções nativas
- Tabelas estruturadas e tabelas dinâmicas
- Validação e segmentação de dados
- Visualização de dados
- Git e GitHub para versionamento e documentação

## Evolução do projeto: Excel VBA

Este projeto representa a primeira etapa de uma sequência de estudos sobre análise de dados e automação.

O projeto complementar de Excel VBA, em desenvolvimento, aplica os conceitos aprendidos em um dashboard de vendas, com foco na automatização da criação de tabelas, tabelas dinâmicas, gráficos, indicadores e segmentações.

| Projeto | Abordagem |
| --- | --- |
| Excel - Dashboard de RH | Construção e análise de dados com os recursos nativos do Excel. |
| Excel VBA - Dashboard de vendas | Programação de macros e automatização de etapas da construção do dashboard. |

## Competências desenvolvidas

- Tratamento e transformação de dados;
- Raciocínio lógico e utilização de fórmulas;
- Análise de informações gerenciais;
- Construção de painéis interativos;
- Visualização e comunicação de resultados;
- Organização de projetos e documentação técnica.

## Privacidade dos dados

O arquivo original contém campos de identificação pessoal, como nomes, CPF, e-mail e datas de nascimento, além de informações salariais. Antes de distribuir publicamente a planilha, é necessário confirmar a origem dos dados e utilizar registros fictícios ou devidamente anonimizados, inclusive nas abas ocultas e nos caches de tabelas dinâmicas.

## Autor

**Eduardo Cordeiro**

GitHub: [TheProgrnew](https://github.com/TheProgrnew)

Projeto de caráter educacional e de desenvolvimento de competências profissionais em análise de dados, Excel e automação de processos.
