# Contratos da Unifesp publicados no PNCP em 2025

Projeto Aplicado I de Ciência de Dados, Universidade Presbiteriana Mackenzie.  
**Autor:** Gustavo Curio Kolbe. Trabalho individual.

**Acesse:** [Notebook da análise](notebooks/analise_exploratoria_unifesp.ipynb) · [Relatório em PDF](Storytelling%20e%20AED.pdf)

## Objetivo

Analisar os valores globais, as vigências e os intervalos entre assinatura e publicação dos contratos da Unifesp. A Etapa 3 reúne a análise exploratória revisada e um roteiro para a apresentação dos resultados. Os indicadores servem de base para a proposta de um painel de consulta e conferência do cadastro.

## Dados

A coleta de 5 de outubro de 2026 no Portal Nacional de Contratações Públicas (PNCP) reuniu 615 registros com publicação em 2025, distribuídos em 19 colunas. A Etapa 3 usa o mesmo CSV da Etapa 2. O recorte principal inclui 183 contratos iniciais de despesa; empenhos, termos de adesão e contratos de receita permanecem na base original, mas ficam fora desse recorte. No CSV distribuído, os identificadores de fornecedores pessoa física foram substituídos por códigos.

## Etapas da análise

1. Conferir os campos e converter valores e datas.
2. Selecionar os contratos iniciais de despesa.
3. Calcular a vigência e o intervalo entre assinatura e publicação em dias corridos.
4. Resumir as distribuições, comparar categorias e avaliar valores atípicos e correlações.
5. Gerar as tabelas e os seis gráficos apresentados no relatório.

## Arquivos

| Caminho | Conteúdo |
| --- | --- |
| [Notebook](notebooks/analise_exploratoria_unifesp.ipynb) | Análise em Python com resultados e gráficos incorporados. |
| [Relatório em PDF](Storytelling%20e%20AED.pdf) | Contexto, análise exploratória, gráficos e roteiro de apresentação. |
| [Esboço do storytelling](docs/Esboco_do_storytelling.md) | Sequência da apresentação e apoio visual. |
| [Base e metadados](dados/) | CSV usado na análise e registro da coleta. |
| [Script de análise](scripts/analise_exploratoria.py) | Gera as tabelas e os gráficos. |
| [Script de coleta](scripts/coletar_dados_pncp.py) | Consulta opcional à API do PNCP. |
| [Tabelas](output/analise/) e [gráficos](output/graficos/) | Resultados da análise. |
| [Dependências](requirements.txt) | Bibliotecas usadas no projeto. |

## Execução

Na raiz do repositório, com Python 3.11 ou superior:

```console
python -m pip install -r requirements.txt
python -m jupyter lab
```

Abra o [notebook](notebooks/analise_exploratoria_unifesp.ipynb), selecione o ambiente Python em que instalou as dependências e execute as células na ordem. Se preferir gerar as saídas sem abrir o Jupyter, execute:

```console
python scripts/analise_exploratoria.py
```

As tabelas ficam em `output/analise/` e os gráficos em `output/graficos/`. Use o CSV que acompanha o projeto para reproduzir os números do relatório. Não é preciso executar o coletor; uma nova consulta à API pode trazer registros atualizados e alterar os resultados.

## Resultados e limitações

- Valor global mediano de R$ 186.000,00 e média de R$ 1.064.308,99 nos 183 contratos.
- Vigência mediana de 365 dias.
- Intervalo mediano de dois dias entre assinatura e publicação. Dos 177 intervalos válidos, 154 foram de até sete dias (87,0%). Os seis intervalos negativos ficaram fora apenas desse indicador.
- Os contratos de serviços representam 149 dos 183 contratos analisados.
- Os cinco maiores fornecedores concentram 87,09% dos valores globais cadastrados.
- Correlação entre valor e vigência: Pearson de 0,208 e Spearman de 0,295, em 183 pares.

Valores globais cadastrados não equivalem a pagamentos realizados. O ano de publicação não é necessariamente o ano de assinatura, e o intervalo entre as duas datas não mede toda a tramitação interna. As categorias têm tamanhos diferentes; valores atípicos e correlações não demonstram irregularidade nem causalidade. O painel é uma proposta acadêmica, sem implantação na Unifesp.

## Fontes

- [Dados abertos do PNCP](https://www.gov.br/pncp/pt-br/acesso-a-informacao/copy_of_dados-abertos)
- [Transparência da Unifesp](https://unifesp.br/reitoria/transparencia/)
- [Consultas, origem dos campos e limites da base](docs/Fontes_e_Coleta.md)
