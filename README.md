# Análise de Leitos Hospitalares – Hospital Vida Plena

![Python](https://img.shields.io/badge/Python-pandas-3776AB?logo=python&logoColor=white)
![Power BI](https://img.shields.io/badge/Power%20BI-dashboard-F2C811?logo=powerbi&logoColor=black)
![Status](https://img.shields.io/badge/status-concluído-brightgreen)

Análise de dados para resolver gargalos no controle e no acompanhamento de leitos de um hospital fictício, o **Hospital Vida Plena**.

## Problema

- Leitos ficam bloqueados por muito tempo
- Leitos podem ser reutilizados sem a limpeza adequada
- Leitos ficam vazios por falta de aviso
- Há perda financeira e falta integração entre as áreas

## Objetivos

- Monitorar a ocupação e a disponibilidade dos leitos
- Facilitar a comunicação entre Enfermagem, Higienização e Administração
- Gerar relatórios de ocupação e de tempo médio de permanência
- Sinalizar os leitos impactados por manutenção
- Propor indicadores para acompanhar a eficiência do processo

## Como foi feito

| Etapa | Ferramenta | O que foi feito |
|---|---|---|
| 1. Base de dados | Excel / CSV | Criação e estruturação de dados simulados de leitos e pacientes |
| 2. Tratamento e análise | Python (pandas) | Detecção e tratamento de inconsistências, cálculo dos indicadores |
| 3. Visualização | Power BI | Visuais e storytelling dos dados |

## Estrutura

```
analise-leitos-hospital/
├── leitos.xlsx, pacientes.xlsx               # dados brutos simulados
├── Leitos_Tratados_Pandas.xlsx               # dados tratados em Python
├── Pacientes_Tratados_Pandas.xlsx
├── Dados_Tratados.xlsx
├── Script_Analysis__.ipynb                   # tratamento e análise (pandas)
├── Analise_HospitalVidaPlena.pbix            # dashboard Power BI
└── Parte_1_Projeto, Parte_2_Projeto, Parte_3_Projeto   # etapas documentadas
```

## Como reproduzir

1. Abra `Script_Analysis__.ipynb` e execute as células para gerar os arquivos tratados.
2. Abra `Analise_HospitalVidaPlena.pbix` no Power BI Desktop.

## Dados

Dados **simulados** criados para o projeto; não há dados reais de pacientes.

## Autor

João Victor Carvalho de Souza · [Currículo online](https://joaovictocarvallho.github.io) · [LinkedIn](https://www.linkedin.com/in/jo%C3%A3o-victor-carvalho-de-souza-750ab81b8)
