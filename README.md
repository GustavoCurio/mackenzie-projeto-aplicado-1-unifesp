# Contratos da Unifesp publicados no PNCP em 2025

Projeto Aplicado I do curso de Ciência de Dados da Universidade Presbiteriana Mackenzie.

**Autor** — Gustavo Curio Kolbe. Trabalho individual.

## Sumário

- [Entrega final](#entrega-final)
- [Objetivo e dados](#objetivo-e-dados)
- [Arquivos](#arquivos)
- [Reprodução da análise](#reprodução-da-análise)
- [Resultados e limitações](#resultados-e-limitações)
- [Fontes](#fontes)

## Entrega final

- [Relatório final da Etapa 4](docs/Etapa_4_Relatorio_Final.pdf)
- [Apresentação no YouTube](https://youtu.be/GMc5Ud-KTjQ)
- [Slides da apresentação](docs/Etapa_4_Apresentacao.pptx)

## Objetivo e dados

Descrever os valores globais, as vigências e os intervalos entre assinatura e publicação dos contratos da Unifesp. A análise fundamenta uma proposta de painel descritivo para consulta e conferência do cadastro.

A coleta na API do Portal Nacional de Contratações Públicas (PNCP), em 5 de outubro de 2026, retornou 615 registros de publicações de 2025. O CSV contém 19 colunas. A análise usa 183 contratos iniciais de despesa. Empenhos, termos de adesão e contratos iniciais de receita permanecem na base de entrada. Nomes e documentos de fornecedores pessoa física foram substituídos por códigos.

## Arquivos

| Caminho | Conteúdo |
| --- | --- |
| [Notebook Jupyter](notebooks/analise_exploratoria_unifesp.ipynb) | Análise em Python com saídas e seis gráficos incorporados. |
| [Script de análise](scripts/analise_exploratoria.py) | Leitura, tratamento, cálculos e exportação dos resultados. |
| [Script de coleta](scripts/coletar_dados_pncp.py) | Consulta opcional à API pública do PNCP. |
| [Dados](dados/) | CSV de entrada e metadados da coleta. |
| [Tabelas e resumo](output/analise/) | Perfil das variáveis, estatísticas, frequências e ocorrências de qualidade. |
| [Gráficos da AED](output/graficos/) | Seis figuras usadas no relatório e na apresentação. |
| [Relatório da Etapa 3](Storytelling%20e%20AED.pdf) | Análise revisada e esboço do storytelling. |
| [Esboço do storytelling](docs/Esboco_do_storytelling.md) | Versão da narrativa preparada na Etapa 3. |
| [Dependências](requirements.txt) | Bibliotecas para executar a análise. |

## Reprodução da análise

Com Python 3.12, execute os comandos na raiz do repositório.

```console
python -m pip install -r requirements.txt
python -m jupyter lab
```

Abra o [notebook](notebooks/analise_exploratoria_unifesp.ipynb), selecione o kernel do ambiente em que as dependências foram instaladas e execute as células na ordem.

Para gerar as tabelas e os gráficos pelo script, execute:

```console
python scripts/analise_exploratoria.py
```

A reprodução usa o CSV distribuído. O SHA-256 nos metadados corresponde ao arquivo UTF-8 com BOM e quebras de linha do Windows (CRLF). O Git pode converter essas quebras para LF, o que muda o hash sem alterar os registros. Uma nova consulta ao PNCP pode mudar os resultados por causa de atualizações do cadastro.

## Resultados e limitações

- A mediana do valor global é de R$ 186.000,00 e a da vigência cadastrada é de 365 dias, em 183 contratos.
- A mediana entre assinatura e publicação é de dois dias. Dos 177 intervalos válidos, 154 (87,0%) são de até sete dias. Seis intervalos negativos ficam fora apenas desse indicador.
- A categoria Serviços reúne 149 dos 183 contratos. Os cinco maiores fornecedores concentram 87,09% da soma dos valores globais cadastrados.
- A associação entre valor e vigência é positiva e modesta. Pearson é 0,208 e Spearman é 0,295, em 183 pares.

Os valores globais cadastrados podem refletir retificações posteriores e não representam pagamentos efetuados em 2025. As comparações descrevem o recorte e dependem do tamanho e da composição das categorias. O painel segue como proposta acadêmica, sem implantação ou validação institucional.

## Fontes

- [PNCP — dados abertos](https://www.gov.br/pncp/pt-br/acesso-a-informacao/copy_of_dados-abertos)
- [Unifesp — transparência](https://unifesp.br/reitoria/transparencia/)
- [Fontes e processo de coleta](docs/Fontes_e_Coleta.md)
