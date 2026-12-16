# Repasse cambial assimétrico para o IPCA no Brasil (2003–2024)

Rascunho de artigo científico (estrutura IMRaD, normas ABNT), notebook e dados de um estudo sobre se o **repasse cambial para a inflação ao consumidor** difere entre **depreciações** e **apreciações** do real.

**Autora:** Leoni Gomes Kronemberger — Faculdade de Economia, Universidade Federal de Juiz de Fora (UFJF)
**Disciplina:** Python, Dados, ML & IA (Introdução à Modelagem Econômica e Ciência de Dados, 2026)
**Status:** rascunho (draft). Não revisado por pares.

> **Escopo.** Este repositório cobre apenas a **Parte A** (assimetria do repasse). A Parte B do projeto original (ancoragem das expectativas de inflação, com dados do Focus) foi **retirada do escopo** e não é reportada aqui.

## Pergunta e método em uma frase

Com dados mensais de jan/2003 a dez/2024 (264 observações), estima-se por MQO, com erros-padrão HAC (Newey-West), um modelo de **defasagens distribuídas** (0 a 7 meses) do IPCA sobre as partes positiva (depreciação) e negativa (apreciação) da variação cambial, com a Selic defasada em um mês como controle, e testa-se a igualdade dos repasses acumulados.

## Principais resultados (execução de 10/12/2026)

| Resultado | Valor |
|---|---|
| Repasse acumulado em 7 meses, depreciação (p.p. de IPCA por 1%) | 0,048 (IC95% −0,017 a 0,112) |
| Repasse acumulado em 7 meses, apreciação | 0,032 (IC95% −0,042 a 0,106) |
| Diferença (dep − apr) | 0,016 (erro-padrão 0,056; p = 0,779) |
| Robustez: sinal da diferença | positivo em 29 de 32 especificações |
| Robustez: p < 0,05 | 3 de 32 (todas com IPCA de comercializáveis, sem AR(1)) |
| Definição alternativa (movimento acumulado em 3 meses) | diferença 0,010 (p = 0,670) |

**Leitura honesta:** nesta amostra e com esta especificação **não há evidência conclusiva de assimetria**. O sinal da diferença é majoritariamente positivo, mas as estimativas são imprecisas (os intervalos incluem zero). As estimativas por subperíodo são **exploratórias** e instáveis (inclusive com diferenças significativas a 5% em sentido oposto, que não resistem a uma correção de Bonferroni). Os resíduos do modelo principal permanecem autocorrelacionados. Os coeficientes são **associações condicionais**, não efeitos causais. Detalhes e limitações no artigo.

## Estrutura

```
.
├── artigo/                       Rascunho do artigo (DOCX e PDF), ABNT, estrutura IMRaD
├── notebooks/
│   └── 01_parte_A_repasse_cambial_assimetrico.ipynb   Notebook (executado) — Parte A
├── scripts/
│   └── baixar_dados.py           Coleta as séries e monta a base mensal
├── data/
│   ├── README.md                 Dicionário de dados, fontes e códigos das séries
│   ├── raw/                      Séries brutas (gerar com o script e fazer commit)
│   └── processed/                Base mensal (idem)
├── figures/                      Figuras geradas na execução de 10/12/2026
├── results/                      Tabelas de resultados (transcritas das saídas do notebook)
├── requirements.txt
└── README.md
```

## Como reproduzir

```bash
git clone <URL-DO-SEU-REPOSITORIO>
cd <pasta>
python -m venv .venv && source .venv/bin/activate      # Windows: .venv\Scripts\activate
pip install -r requirements.txt
python scripts/baixar_dados.py                          # baixa as séries (precisa de internet) e gera data/processed/base_mensal.csv
jupyter notebook notebooks/01_parte_A_repasse_cambial_assimetrico.ipynb   # Kernel > Restart & Run All
```

O notebook pode ser aberto a partir da raiz ou de `notebooks/`. Se `data/raw/` já tiver os CSV, ele não baixa nada. Para forçar nova coleta, apague os arquivos de `data/raw/`.

**Ambiente da execução registrada:** Python 3.13; pandas 2.2.3; numpy 2.4.6; scipy 1.16.3; statsmodels 0.15.0; matplotlib 3.10.0; seaborn 0.13.2; requests 2.34.2. O modelo é determinístico (não há componente aleatório).

**Se os números mudarem:** os dados do BCB e do IBGE podem ser revisados e novas observações podem surgir. Os resultados do artigo referem-se à coleta de dez/2026.

## Fontes de dados

BCB/SGS 1 (PTAX), BCB/SGS 4447 (IPCA comercializáveis), BCB/SGS 4390 (Selic acumulada no mês), BCB/SGS 433 (IPCA, só conferência) e IBGE/SIDRA tabela 1737 (IPCA). Detalhes em [`data/README.md`](data/README.md).

## Transparência e limites de evidência

- **Especificação principal fixada** (K = 7, Selic(t−1)), mas **sem pré-registro formal**: K = 7 foi escolhido com base em critérios exploratórios (AIC e correlações defasadas) e depois de a autora ter visto resultados de assimetria para outros valores de K.
- **Todas** as especificações estimadas no notebook estão reportadas (artigo, apêndice A, e `results/`); não há seleção de resultados.
- Os subperíodos do notebook (2003–2010, 2011–2018, 2019–2024) **diferem** dos subperíodos descritivos da seção 4.2 do notebook; ambos são exploratórios.
- Limitações principais: um único controle (Selic, que também reage ao câmbio e à inflação); autocorrelação residual; 18 parâmetros em 264 observações; ausência de controles para commodities e atividade; coeficientes constantes por 22 anos.

## Uso de IA generativa

Foram usadas ferramentas de IA generativa: **Claude (Anthropic)** — estruturação da proposta e do notebook, conferência de referências, pesquisa de documentação de fontes, redação de rascunhos de código e texto, e, nesta versão do repositório, o artigo, os scripts e esta documentação; e **ChatGPT (OpenAI)** — revisão e alteração do código de coleta, diagnóstico e estimação, conforme declarado pela autora. A declaração completa, por etapa, está na seção "Declaração de uso de ferramentas de IA generativa" do artigo. Execução do código, conferência dos resultados e decisões finais são da autora.

## Como citar

KRONEMBERGER, L. G. **Assimetria do repasse cambial para a inflação ao consumidor no Brasil (2003–2024)**: rascunho. Juiz de Fora: UFJF, 2026. Repositório: <URL-DO-SEU-REPOSITORIO>.

## Licença

A definir pela autora (por exemplo, MIT para o código e CC BY 4.0 para o texto). Enquanto não houver licença, aplicam-se os direitos autorais padrão. Os dados são públicos, de responsabilidade do BCB e do IBGE; consulte os termos de uso das fontes.
