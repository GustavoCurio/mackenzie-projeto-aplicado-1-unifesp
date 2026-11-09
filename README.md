# Contratos da Unifesp publicados no PNCP em 2025

Projeto Aplicado I — Ciência de Dados — Universidade Presbiteriana Mackenzie.

**Autor:** Gustavo Curio Kolbe. Trabalho individual.

## Sumário

- [Objetivo](#objetivo)
- [Dados](#dados)
- [Arquivos](#arquivos)
- [Execução](#execução)
- [Resultados e limitações](#resultados-e-limitações)
- [Fontes](#fontes)

## Objetivo

Descrever os valores globais, as vigências e os intervalos entre assinatura e publicação dos contratos da Unifesp. A Etapa 3 reúne a análise exploratória revisada e o esboço do storytelling previsto para a apresentação final. A proposta é usar esses indicadores como base de um painel descritivo para consulta e conferência do cadastro.

## Dados

A fonte é o Portal Nacional de Contratações Públicas (PNCP). A coleta de 05/10/2026 retornou 615 registros e 19 colunas, com publicação em 2025. O arquivo é o mesmo utilizado na Etapa 2, para manter a comparação dos resultados.

<<<<<<< Updated upstream
A base possui 615 registros e 19 colunas. Para a comparação principal, foram selecionados 183 contratos iniciais de despesa. Empenhos, termos de adesão e contratos de receita permanecem na base original, mas ficam fora desse recorte. Os nomes e documentos de fornecedores pessoas físicas foram substituídos por códigos no CSV distribuído.

## Etapas da análise

1. Leitura do CSV e conferência dos identificadores e das colunas.
2. Conversão dos valores e das datas.
3. Seleção dos contratos iniciais de despesa.
4. Cálculo da vigência e do intervalo de publicação em dias corridos.
5. Cálculo de médias, medianas, modas, quartis, percentis e medidas de dispersão.
6. Comparação por categoria, identificação de outliers e análise de correlações.
7. Geração das tabelas e dos gráficos.

## Reprodução

Recomenda-se Python 3.11 ou superior. Dentro desta pasta:

```console
python -m pip install -r requirements.txt
python scripts/analise_exploratoria.py
```

As tabelas são gravadas em `output/analise` e os seis gráficos em `output/graficos`. O arquivo `dados/metadados_coleta.json` registra a origem e as informações da coleta.

Os códigos contêm comentários sobre os filtros e os cálculos.

Para uma nova coleta opcional:

```console
python scripts/coletar_dados_pncp.py
```

Para reproduzir os resultados apresentados no trabalho, utilize o CSV que acompanha o projeto. Uma nova coleta pode trazer alterações nos registros do PNCP e, por isso, produzir resultados diferentes. As respostas brutas da API são armazenadas em `.backup_local` e não fazem parte da publicação.

## Principais resultados

- Mediana do valor global: R$ 186.000,00; vigência mediana: 365 dias.
- Intervalo de publicação mediano: 2 dias, com 177 registros válidos.
- Seis intervalos negativos excluídos apenas desse indicador; um valor zero mantido e sinalizado.
- Pearson: 0,208; Spearman: 0,295, em 183 pares. O gráfico logarítmico mostra 182 valores positivos.
- Cinco fornecedores concentram 87,09% da soma dos valores globais cadastrados.

## Limitações

Os valores globais correspondem ao cadastro disponível na coleta e não representam pagamentos realizados em 2025. As vigências também podem refletir alterações e prorrogações. O intervalo entre assinatura e publicação não mede o tempo de tramitação interna.

As categorias têm quantidades diferentes de contratos, o que limita algumas comparações. Outliers e concentração de valores indicam pontos para análise, mas não comprovam irregularidades. As correlações não demonstram causalidade. O painel de acompanhamento é uma proposta do projeto e não foi implantado na Unifesp.
=======
O recorte principal contém 183 contratos iniciais de despesa. Os seis intervalos negativos entre assinatura e publicação foram sinalizados e excluídos apenas desse indicador, que utiliza 177 registros. Um valor global zero foi mantido. Não há valores ausentes nas 19 colunas de entrada. Identificadores de fornecedores pessoa física foram substituídos por códigos.
>>>>>>> Stashed changes

## Arquivos

| Caminho | Conteúdo |
| --- | --- |
<<<<<<< Updated upstream
| `scripts/` | Códigos de coleta e análise exploratória. |
| `dados/` | Base CSV e metadados da coleta. |
| `output/analise/` | Tabelas e resumo dos cálculos. |
| `output/graficos/` | Gráficos da análise exploratória. |
| `docs/` | Informações sobre as fontes e a aquisição dos dados. |
| `requirements.txt` | Bibliotecas necessárias para executar a análise. |
=======
| `notebooks/analise_exploratoria_unifesp.ipynb` | Análise em células Python, com saídas e seis gráficos incorporados. |
| `scripts/analise_exploratoria.py` | Mesmos cálculos no formato de script Python. |
| `scripts/coletar_dados_pncp.py` | Coleta opcional dos registros na API do PNCP. |
| `dados/` | CSV e metadados da coleta. |
| `output/analise/` | Tabelas, estatísticas, perfil das 19 colunas, frequências e ocorrências de qualidade. |
| `output/graficos/` | Seis figuras usadas no relatório e no storytelling. |
| `docs/Esboco_do_storytelling.md` | Sequência da apresentação, falas sugeridas e apoio visual. |
| `docs/Fontes_e_Coleta.md` | Consultas, origem dos campos e limites dos dados. |
| `Etapa 3 - Storytelling e AED revisada.pdf` | Documento com contexto, metadados, AED, gráficos e roteiro. |
| `Etapa 3 - Storytelling e AED revisada.docx` | Versão editável do documento. |

O relatório tem nove páginas. O contexto e os metadados estão nas páginas 2 e 3, as estatísticas na página 4, os seis gráficos nas páginas 5 a 7 e o esboço do storytelling na página 8. Os detalhes de todas as variáveis permanecem no notebook e nas tabelas exportadas.

## Execução

Na pasta da Etapa 3, com Python instalado:

```console
python -m pip install -r requirements.txt
python -m jupyter lab
```

Abra `notebooks/analise_exploratoria_unifesp.ipynb`, selecione um kernel Python do ambiente em que as dependências foram instaladas e execute todas as células na ordem. O notebook procura a pasta `dados` a partir da pasta da etapa ou de `notebooks`.

Para executar apenas o script:

```console
python scripts/analise_exploratoria.py
```

Não é necessário executar o coletor para reproduzir os resultados. Uma nova consulta pode atualizar o cadastro e alterar os números, exigindo revisão das interpretações.

## Resultados e limitações

- Mediana do valor global: R$ 186.000,00; média: R$ 1.064.308,99, nos 183 contratos.
- Vigência mediana: 365 dias.
- Intervalo mediano de publicação: dois dias, nos 177 intervalos válidos; 154 são de até sete dias (87,0%).
- Serviços: 149 dos 183 contratos; grupos menores exigem cuidado nas comparações.
- Cinco maiores fornecedores: 87,09% da soma dos valores globais cadastrados.
- Correlação entre valor e vigência: Pearson 0,208 e Spearman 0,295, nos 183 pares válidos.

Os valores globais não são pagamentos efetuados em 2025. As publicações não representam necessariamente assinaturas em 2025, e a coleta de 2026 pode incluir retificações. Correlações, outliers e concentração não comprovam causalidade ou irregularidade. O painel é uma proposta acadêmica, sem implantação ou validação institucional.

As descrições de cada variável diferenciam campos numéricos, datas, categorias e identificadores. Variância e desvio padrão não são atribuídos a nomes, identificadores e categorias. Os sinais por IQR são mantidos para conferência, sem remoção automática.

## Fontes

- [PNCP — dados abertos](https://www.gov.br/pncp/pt-br/acesso-a-informacao/copy_of_dados-abertos).
- [Unifesp — transparência](https://unifesp.br/reitoria/transparencia/).
- [Consultas e processo de coleta](docs/Fontes_e_Coleta.md).
- [Repositório do projeto](https://github.com/GustavoCurio/mackenzie-projeto-aplicado-1-unifesp).
>>>>>>> Stashed changes
