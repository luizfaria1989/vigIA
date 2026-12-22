# vigIA: previsão de risco de incêndio em Goiás

Previsão diária do risco de focos de incêndio nos municípios de Goiás para os próximos 5 dias, com **modelos LightGBM** e mapa interativo atualizado automaticamente.

[![Testes](https://img.shields.io/github/actions/workflow/status/luizfaria1989/vigIA/tests.yml?branch=main&style=for-the-badge&logo=githubactions&logoColor=white&label=testes)](https://github.com/luizfaria1989/vigIA/actions/workflows/tests.yml)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![LightGBM](https://img.shields.io/badge/LightGBM-02569B?style=for-the-badge)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white)
[![Acessar o site](https://img.shields.io/badge/Acessar_o_site-F85149?style=for-the-badge&logo=googlechrome&logoColor=white)](https://vig-ia.vercel.app/)

![Tela principal do vigIA](./assets/telaPadrao.png)

## Destaques

- **AUC de 0,816 na validação com dados de 2026** no modelo de municípios. No limiar de 0,3, ele captura 79,2% dos focos reais com precisão de 95,3%.
- **Dois modelos complementares:** um para os 244 municípios do Cerrado goiano e outro para 2.976 células de cerca de 11 km², que detalha o risco dentro de cada município.
- **Produção leve e automática:** o pipeline diário usa cerca de 1 MB de tabelas de consulta no lugar dos 1,7 GB de dados de treino, roda em cerca de 6 minutos no GitHub Actions e publica o site no Vercel sem intervenção humana.
- **Dados 100% abertos:** focos de queimada do INPE (BDqueimadas) e clima do Open-Meteo, de 2015 a 2025.

## O que é

O vigIA é um sistema de previsão de risco de queimadas para o estado de Goiás. A cada dia, modelos de aprendizado de máquina analisam dados climáticos e históricos de focos de incêndio para estimar a probabilidade de ocorrência de fogo nos próximos 5 dias, por município e por célula espacial de ~11 km².

## Como usar

No [site](https://vig-ia.vercel.app/), cada município é colorido de acordo com o risco previsto:

- **Vermelho**: risco alto
- **Laranja**: risco médio
- **Verde**: risco baixo

Use a barra de dias no topo para navegar entre os próximos 5 dias. O ranking lateral mostra os municípios em ordem decrescente de risco. Clique em qualquer município para ver o detalhamento espacial interno (células de ~11 km²).

## Atualização

O boletim é gerado automaticamente todos os dias às 03h (horário de Brasília) com base nos dados climáticos mais recentes. Nenhuma ação é necessária.

## Escopo e limitações

- Cobre 244 municípios de Goiás no bioma Cerrado.
- Goiás possui 246 municípios; Gouvelândia e São Simão (bioma Mata Atlântica) estão fora do escopo do modelo e aparecem sinalizados no mapa.
- As previsões são probabilísticas: indicam risco relativo, não certeza de ocorrência.
- Modelos treinados com dados de 2015 a 2025 (INPE BDqueimadas + Open-Meteo).

## Documentação

- [Documentação técnica do projeto](pbl/docs/DOCUMENTACAO_PBL.md): arquitetura em dois estágios, dados, modelagem, comparação entre LightGBM, XGBoost e Random Forest, pipeline de produção e resultados.
- [Relatório de prontidão para produção](manutencao/relatorio_prontidao.md): estratégia de lançamento, testes de estabilidade, segurança, critérios de liberação e plano de rollback.
- [Plano de monitoramento](manutencao/plano_de_monitoramento.md): métricas, limiares, alertas e cadência de revisão do sistema em produção.

## Minha contribuição

Neste fork, fiquei responsável pela garantia de qualidade e pela preparação do sistema para produção:

- **Portão de qualidade do boletim** ([`tests/test_forecast.py`](tests/test_forecast.py)): 22 testes em pytest que validam o `forecast.json` antes de ele ir para o ar, em cinco grupos: estrutura, valores, coerência entre risco e probabilidade, cobertura dos municípios e frescor do boletim.
- **Monitor de produção** ([`tests/monitoring/monitor_forecast.py`](tests/monitoring/monitor_forecast.py)): acompanha a saúde do sistema, a qualidade dos dados e a saída do modelo, com status OK, ALERTA ou FALHA e histórico em CSV para dashboard. Usa só a biblioteca padrão do Python.
- **Integração contínua** ([`.github/workflows/`](.github/workflows/)): os testes rodam a cada push e, todos os dias, logo depois da previsão, junto com o monitor.
- **Documentos de manutenção** ([`manutencao/`](manutencao/)): o relatório de prontidão para produção e o plano de monitoramento.

## Contexto acadêmico

Projeto do grupo 4 da disciplina **FGA0083 — Aprendizado de Máquina** (FCTE/UnB, 2026.1, turma 01). O repositório principal do grupo é [`guivilela7/vigIA`](https://github.com/guivilela7/vigIA).

**Autores**: Felipe Rodrigues, João Paulo Cristo, Guilherme Vilela e Luiz Guilherme Faria
