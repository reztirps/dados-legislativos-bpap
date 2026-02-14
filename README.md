# Dados Legislativos (BPAP x APIs) - Coleta, Processamento e Análise

Este projeto realiza o cruzamento e a análise de dados legislativos de diversas fontes, incluindo uma base de dados própria (BPAP) e fontes públicas como o LexML e as APIs da Câmara dos Deputados e do Senado Federal. Ele se dá no âmbito do artigo "O fortalecimento do Congresso e a formulação de leis no Brasil pós-redemocratização", publicado na Revista Brasileira de Ciência Política (RBCP).

## Estrutura do Projeto

O projeto está organizado da seguinte forma:

- **notebooks Jupyter**: utilizados para a coleta, limpeza, e análise dos dados.
- **input/**: Armazena os dados brutos utilizados no projeto, provenientes de diferentes fontes.
- **output/**: Contém os dados processados e limpos, prontos para a análise.
- **generated_files/**: Contém arquivos gerados durante o processo de coleta de dados.
- **output_exploration/**: Contém os resultados da análise exploratória, como gráficos e planilhas.
- **docs/**: Documentação. Inclui um dicionário de variáveis dos bancos de dados criados no projeto após o cruzamento e processamento dos dados de origem.

## Notebooks Principais

- **bills.ipynb**: Realiza a limpeza e o cruzamento dos dados legislativos da base BPAP com os dados obtidos das APIs da Câmara e do Senado. Os dados de entrada estão na pasta `input` e os dados de saída são salvos na pasta `output`.
- **exploration.ipynb**: Este notebook utiliza os dados coletados e processados pelo `bills.ipynb` para realizar uma análise exploratória e gerar gráficos e tabelas para o artigo "O fortalecimento do Congresso e a formulação de leis no Brasil pós-redemocratização".
- **lexml.ipynb**: Este notebook era utilizado para a coleta de dados do LexML. Atualmente, a API do LexML não está mais funcional, e os dados são coletados por meio de raspagem de dados.

## Como Executar o Projeto

Para executar o projeto, é necessário ter um ambiente Python com as bibliotecas listadas no arquivo `requirements.txt` (Obs: este arquivo não existe, mas seria uma boa prática adicioná-lo).

1. Instale as dependências: `pip install -r requirements.txt`
2. Execute os notebooks na ordem desejada.

## Fontes de Dados

- **BPAP**: Base de dados do _Brazilian Policy Agendas Project_, incluindo dados extraídos do LexML enriquecidos com informações de áreas temáticas e outros dados.
- **LexML**: Portal do governo de dados legislativos e jurídicos.
- **APIs da Câmara e do Senado**: Interfaces de programação de aplicações dos portais de dados públicos do Congresso Nacional que permitem o acesso a dados públicos sobre a atividade legislativa.

## Autores

- Beatriz Rey, <https://orcid.org/0009-0001-4915-2385> (<beatrizrey@usp.br>)
- Andre Spritzer, <https://orcid.org/0009-0002-4232-1585> (<spritzer@inf.ufrgs.br>)
- Felipe Brasil, <https://orcid.org/0000-0001-7282-0110> (<fbrasil.pp@gmail.com>)
