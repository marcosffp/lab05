<img width="1600" style="height:auto; border-radius: 12px;" alt="banner" src="assets/banner.png" />

# 🏛️ LAB05 — Canais de atendimento da PBH: tempo e taxa de encerramento

> Análise observacional dos dados abertos de solicitações dos cidadãos de Belo Horizonte (BH Digital): para um mesmo serviço, o tempo de encerramento e a proporção de solicitações encerradas diferem conforme o canal (Portal de Serviços, PBH APP, Telefone 156 e Presencial)?

**Curso:** Engenharia de Software
**Disciplina:** Laboratório de Experimentação de Software (PUC Minas, Campus Lourdes, noite, 2026/2)
**Professor:** Danilo Maia
**Integrantes:** Marcos Alberto Ferreira Pinto · Guilherme de Almeida Rocha Vieira · Arthur Soares
**Metodologia:** v3.0 (dados abertos; sem participantes)

> Os nomes vêm dos perfis do GitHub e ainda precisam de confirmação do grupo (pendência P14 em [docs/decisoes.md](./docs/decisoes.md)).

![Python](https://img.shields.io/badge/Python-3.12-3776AB?style=for-the-badge&logo=python&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-3.0.6-150458?style=for-the-badge&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-2.5.3-013243?style=for-the-badge&logo=numpy&logoColor=white)
![SciPy](https://img.shields.io/badge/SciPy-1.16.3-8CAAE6?style=for-the-badge&logo=scipy&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-3.11.2-11557C?style=for-the-badge&logo=plotly&logoColor=white)
![pytest](https://img.shields.io/badge/pytest-9.1.1-0A9EDC?style=for-the-badge&logo=pytest&logoColor=white)
![Dados](https://img.shields.io/badge/Dados-CC--BY-lightgrey?style=for-the-badge)

---

## Sumário

- [Visão geral](#-visão-geral)
- [Objetivos e perguntas de pesquisa](#-objetivos-e-perguntas-de-pesquisa)
- [Hipóteses](#-hipóteses)
- [Principais resultados](#-principais-resultados)
- [Estrutura do repositório](#-estrutura-do-repositório)
- [Ambiente e versões](#️-ambiente-e-versões)
- [Instalação](#-instalação)
- [Como rodar o pipeline e os testes](#-como-rodar-o-pipeline-e-os-testes)
- [Reprodutibilidade](#-reprodutibilidade)
- [Documentação](#-documentação)
- [Regras do grupo](#-regras-do-grupo)
- [Pendências principais](#-pendências-principais)
- [Licença](#-licença)

---

## 📌 Visão geral

O estudo observa o **Portal de Serviços (plataforma SYDLE ONE) e o aplicativo PBH APP** em operação, pelas solicitações que eles registram e que a PBH publica como dados abertos. Telefone 156 e Presencial (BH Resolve) entram como **canais de comparação**, porque registram solicitações no mesmo sistema.

- **Fonte:** [CKAN da PBH](https://ckan.pbh.gov.br/dataset/solicitacoes-dos-cidadaos-por-meio-dos-canais-de-atendimento-da-pbh), licença CC-BY, 10 CSVs.
- **Cobertura real: maio/2020 a julho/2023.** O dataset não tem 2024–2026.
- **Sem participantes, sem sessões, sem planilhas manuais.** A metodologia anterior (experimento com pessoas) foi descontinuada; ver [docs/arquivo/](./docs/arquivo/s01-metodologia-participantes/README.md).
- O resultado é **associação**, não causa. **Encerrada não significa resolvida.**

## 🎯 Objetivos e perguntas de pesquisa

**Objetivo (GQM):** analisar as solicitações registradas no BH Digital, com o propósito de comparar, com respeito ao tempo e à taxa de encerramento, do ponto de vista da gestão do atendimento ao cidadão, no contexto dos dados abertos da PBH de maio/2020 a julho/2023.

| Pergunta | O que responde |
|---|---|
| Q1 | Quais canais têm menor tempo mediano de encerramento? |
| Q2 | A proporção encerrada difere entre canais? |
| Q3 | As diferenças permanecem dentro do mesmo serviço? |
| Q4 | Quais serviços diferem mais entre canais? |

## 🧪 Hipóteses

As hipóteses (H-Q1, H-Q2, H-Q3p, H-Q3t, H-S, H-O e os testes dos sinais) são todas bicaudais e estão na tabela da §3.1 de [docs/metodologia.md](./docs/metodologia.md), com teste, regra de decisão e arquivo onde está cada resultado.

> **Ressalva:** as hipóteses só foram escritas formalmente depois de os resultados existirem. Não são pré-registradas.

## 📊 Principais resultados

Números gerados por `scripts/pipeline.py` e conferidos em [resultados/resumo.md](./resultados/resumo.md).

| Etapa | Registros |
|---|---:|
| Base analítica (sem duplicatas) | 1.480.736 |
| Elegíveis na análise principal | 1.042.926 |

| Canal | Solicitações | % encerrada ≤ 90 d | Mediana (dias) |
|---|---:|---:|---:|
| Portal de Serviços | 549.574 | 87,0% | 3 |
| PBH APP | 329.202 | 90,7% | 3 |
| Telefone 156 | 114.093 | 84,8% | 20 |
| Presencial (BH Resolve) | 50.057 | 10,6% | 4 |

- Sem controlar o serviço, os canais parecem muito diferentes. **Controlar o serviço reduz muito o efeito.**
- Portal × PBH APP: diferença desprezível no tempo (delta de Cliff 0,088), com leve vantagem do APP.
- Telefone 156 é mais lento na maioria dos serviços em comum, de forma desprezível.
- **Presencial é inconclusivo:** um serviço (recurso à JARI) domina a proporção e outro (Tapa-Buraco) define o sinal do tempo.

**Ressalvas honestas:** estudo observacional; o cidadão escolhe o canal (autosseleção); "encerrada" é encerramento administrativo; o tempo depende sobretudo do órgão que executa o serviço, não do software; as conclusões valem para 2020–2023; as decisões de desenho (90 dias, mínimo de 30 por célula) não foram validadas pelo professor (P16). Detalhes em [docs/conclusoes_limitacoes.md](./docs/conclusoes_limitacoes.md).

## 📁 Estrutura do repositório

```
pbh-citizen-service-channels-analysis/
├── README.md · requirements.txt
├── assets/
│   ├── banner.png                 ← banner do topo
│   └── banner-institucional.svg   ← banner do rodapé
├── scripts/
│   ├── config.py         ← fonte, mapa de canais, lista branca de colunas, parâmetros
│   ├── coleta.py         ← download via API do CKAN (1 req/s, fora do repo)
│   ├── tratamento.py     ← leitura, anonimização, normalização, classificação
│   ├── estatistica.py    ← métricas, testes, tamanhos de efeito, Holm
│   ├── impacto.py        ← estimativa de impacto (associação, não causa)
│   ├── visualizacao.py   ← gráficos e painel HTML
│   └── pipeline.py       ← orquestra tudo (ponto de entrada)
├── tests/                ← pytest, só com dados sintéticos (tests/sintetico.py)
├── dados/                ← dicionário, manifesto, qualidade (base processada fica fora do git)
├── resultados/           ← saídas do pipeline: resumo.md, painel.html, figuras/, tabelas/
└── docs/
    ├── metodologia.md · decisoes.md · documento_final.md
    ├── interpretacao_resultados.md · impacto.md · conclusoes_limitacoes.md
    ├── apresentacao/     ← slides, roteiro e banco de perguntas
    ├── enunciado/        ← enunciado oficial (PDF)
    ├── evidencias/       ← critérios do software, ética e verificação do pipeline
    └── arquivo/          ← metodologia anterior, DESCONTINUADA (só histórico)
```

## ⚙️ Ambiente e versões

| Item | Versão |
|---|---|
| Python | 3.12 |
| pandas | 3.0.6 |
| NumPy | 2.5.3 |
| SciPy | 1.16.3 |
| Matplotlib | 3.11.2 |
| pytest | 9.1.1 |

Acesso à internet e ~400 MB de download na primeira execução completa.

## 📥 Instalação

```bash
git clone https://github.com/marcosffp/pbh-citizen-service-channels-analysis.git
cd pbh-citizen-service-channels-analysis
python3.12 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
```

No Windows (Git Bash): `py -3.12 -m venv .venv && source .venv/Scripts/activate`.

## ▶️ Como rodar o pipeline e os testes

```bash
python scripts/pipeline.py     # pipeline completo
python -m pytest               # testes (dados sintéticos, sem rede)
```

Em ~8–9 min (download) + ~1 min (processamento) o pipeline baixa os 10 CSVs pela API do CKAN (1 req/s) para uma pasta temporária **fora do repositório**, descarta as colunas de endereço na leitura, gera a base anonimizada, analisa e produz os gráficos. Os CSVs brutos são apagados ao final.

| Variação | Comando |
|---|---|
| Guardar os CSVs para não baixar de novo (pasta fora do repo). **Os CSVs brutos têm endereço e coordenadas: apague a pasta ao terminar** (`rm -rf ~/.cache/lab05`) | `python scripts/pipeline.py --cache-dir ~/.cache/lab05` |
| Usar CSVs já baixados (sem rede) | `python scripts/pipeline.py --entrada ~/pasta_com_csvs` |
| Só a análise, a partir da base pronta | `python scripts/pipeline.py --base dados/processados/solicitacoes_analiticas.csv.gz` |
| Outros parâmetros | `--horizonte-dias 90` `--min-celula 30` |

O pipeline recusa pastas de CSV bruto dentro do repositório (os originais têm logradouro, número e coordenadas).

### Onde estão as saídas

| Saída | Caminho |
|---|---|
| Resumo (números gerados pelo código) | `resultados/resumo.md` |
| Painel interativo-estático (abra no navegador) | `resultados/painel.html` |
| Documento final | `docs/documento_final.md` |
| Apresentação de 10 min | `docs/apresentacao/` (abra `slides.html`; PDF em `slides.pdf`) |
| Gráficos (PNG) | `resultados/figuras/` |
| Tabelas (CSV) | `resultados/tabelas/` |
| Todos os resultados em JSON | `resultados/resultados.json` |
| Manifesto da coleta (URLs, tamanhos, SHA-256) e qualidade | `dados/manifesto_coleta.json`, `dados/qualidade_dados.json` |
| Base analítica anonimizada (não versionada) | `dados/processados/solicitacoes_analiticas.csv.gz` |

## 🔁 Reprodutibilidade

- Versões das dependências fixadas em `requirements.txt`.
- Um comando (`python scripts/pipeline.py`) refaz coleta, tratamento, estatística e gráficos.
- O manifesto da coleta registra URLs, tamanhos e SHA-256 dos CSVs.
- Os testes usam só dados sintéticos e rodam sem rede.
- Todos os números do resumo e do painel são gerados pelo código a partir dos dados.
- Limite de coleta: 1 requisição por segundo ao CKAN, com user-agent identificado.

## 📚 Documentação

- [Metodologia](./docs/metodologia.md): problema, GQM, hipóteses, métricas, análise, sete categorias, ameaças à validade.
- [Decisões, pendências e divergências](./docs/decisoes.md)
- [Documento final](./docs/documento_final.md)
- [Interpretação dos resultados](./docs/interpretacao_resultados.md) · [Impacto](./docs/impacto.md) · [Conclusões e limitações](./docs/conclusoes_limitacoes.md)
- [Dicionário de dados](./dados/dicionario_de_dados.md)
- [Ética e robots.txt do CKAN](./docs/evidencias/etica_robots_ckan.md)
- [Enunciado oficial (PDF)](./docs/enunciado/ENUNCIADO_LAB05.pdf)

## 📏 Regras do grupo

1. **Nunca** versionar CSV bruto da PBH (tem endereço e coordenadas) nem colunas de localização.
2. Respeitar o limite de 1 requisição por segundo ao CKAN (já implementado), identificar o acesso (user-agent) e conferir o `robots.txt` antes de rodar de novo.
3. **Não inventar** números, fontes, aprovações ou resultados; o que não foi comprovado fica como pendência.
4. Qualquer mudança em horizonte, mínimo por célula, definições ou testes é decisão metodológica: registrar em [docs/decisoes.md](./docs/decisoes.md) §5.
5. Não interpretar as "situações" de atendimento nem os canais "Integração entre Sistemas"/"Origem Interna" além do que a PBH documenta.

## 🚧 Pendências principais

Detalhes em [docs/decisoes.md](./docs/decisoes.md) §3 e [docs/pendencias_entrega.md](./docs/pendencias_entrega.md).

| ID | Pendência | Quem |
|---|---|---|
| P15 | Mudança de metodologia (dados abertos no lugar de participantes): aprovada verbalmente em aula (informado pelo grupo); registro escrito opcional | Grupo |
| P16 | Decisões de desenho sem validação específica do professor: coorte madura de 90 dias, mínimo de 30 por célula, estratificação por serviço | Professor |
| P17 | Confirmar com a PBH (SUMOG) se existem dados posteriores a jul/2023 e o significado dos canais/situações não documentados | Grupo |
| P13 | Datas reais de S02, S03 e entrega final | Grupo |
| P14 | Confirmar nomes completos (hoje vêm dos perfis do GitHub) | Grupo |

## 📄 Licença

Este repositório **não tem arquivo de licença** para o código. Os dados de origem são da PBH, sob licença **CC-BY** (uso livre com citação da fonte): [dicionário de dados](./dados/dicionario_de_dados.md).

---

<div align="center">
  <img width="70%" alt="pucminas" src="assets/banner-institucional.svg"/>
</div>
<p align="center">Fonte do banner: <a href="https://github.com/joaopauloaramuni">João Paulo Carneiro Aramuni</a></p>

---
