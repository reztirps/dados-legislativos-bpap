
# Dicionário de Variáveis

Este documento descreve as variáveis presentes nos arquivos de saída gerados pelo projeto.

## Origem dos Dados

Os dados são provenientes de diversas fontes:

*   **BPAP (Banco de Proposições e Atividades Parlamentares):** Base de dados interna com informações sobre proposições legislativas.
*   **LexML Brasil:** Padrão de organização de informações legislativas e jurídicas.
*   **API da Câmara dos Deputados:** Interface de programação de aplicações da Câmara dos Deputados do Brasil.
*   **API do Senado Federal:** Interface de programação de aplicações do Senado Federal do Brasil.
*   **Coalizões de Octávio Amorim Neto:** Dados sobre as coalizões de governo no Brasil.

## Descrição das Variáveis

| Nome da Variável | Descrição | Origem |
| --- | --- | --- |
| `Data` | Data da proposição. | BPAP |
| `Identificação` | Identificação da proposição no formato original. | BPAP |
| `Legislatura` | Legislatura em que a proposição foi apresentada. | BPAP |
| `Tipo de Documento` | Tipo de documento da proposição (e.g., PEC, PL, PLC). | BPAP |
| `Presidente` | Presidente da República em exercício na data da proposição. | BPAP |
| `Partido político` | Partido político do presidente da República. | BPAP |
| `Ementa` | Ementa da proposição. | BPAP |
| `Indexação` | Termos de indexação da proposição. | BPAP |
| `Link` | Link para o texto completo da proposição no LexML. | LexML |
| `Código` | Código temático da proposição. | BPAP |
| `Subcódigo` | Subcódigo temático da proposição. | BPAP |
| `ID` | Identificador único da proposição no BPAP. | BPAP |
| `Autoridade` | Autoridade que apresentou a proposição (Câmara ou Senado). | BPAP |
| `Norma Gerada` | Norma gerada a partir da proposição (se houver). | LexML |
| `lexml_id` | Identificador único da proposição no LexML. | LexML |
| `urn_camara` | URN (Uniform Resource Name) da proposição na Câmara. | LexML |
| `urn_senado` | URN da proposição no Senado. | LexML |
| `urn_congresso` | URN da proposição no Congresso Nacional. | LexML |
| `urn_outros` | Outras URNs associadas à proposição. | LexML |
| `Origem` | Casa de origem da proposição (Câmara ou Senado). | LexML |
| `siglaTipo` | Sigla do tipo de proposição (e.g., PEC, PL, PLP). | Extraído da URN |
| `ano` | Ano da proposição. | Extraído da URN |
| `numero` | Número da proposição. | Extraído da URN |
| `proposicao_id` | ID da proposição na API da casa legislativa correspondente. | API da Câmara/Senado |
| `codigoMateria` | Código da matéria no Senado. | API do Senado |
| `objetivo` | Objetivo da proposição (apenas para o Senado). | API do Senado |
| `complemento` | Complemento do objetivo (apenas para o Senado). | API do Senado |
| `ementa_api` | Ementa da proposição obtida da API. | API da Câmara/Senado |
| `data_apresentacao` | Data de apresentação da proposição. | API da Câmara/Senado |
| `tramitando` | Booleano que indica se a proposição está em tramitação. | API da Câmara/Senado |
| `data_situacao` | Data da última situação da proposição. | API da Câmara/Senado |
| `sigla_orgao` | Sigla do órgão em que a proposição está tramitando. | API da Câmara/Senado |
| `nome_orgao` | Nome do órgão em que a proposição está tramitando. | API da Câmara/Senado |
| `situacao_sigla` | Sigla da situação da proposição. | API da Câmara/Senado |
| `situacao_descricao` | Descrição da situação da proposição. | API da Câmara/Senado |
| `autor_id` | ID do autor da proposição. | API da Câmara/Senado |
| `autor_nome` | Nome do autor da proposição. | API da Câmara/Senado |
| `autor_tipo` | Tipo do autor (e.g., Deputado, Senador, Comissão). | API da Câmara/Senado |
| `autor_ordem` | Ordem de assinatura do autor. | API da Câmara/Senado |
| `autor_partido_apresentacao` | Partido do autor no momento da apresentação. | API da Câmara/Senado |
| `autor_uf_apresentacao` | UF do autor no momento da apresentação. | API da Câmara/Senado |
| `autor_partido_situacao` | Partido do autor na data da última situação. | API da Câmara/Senado |
| `autor_uf_situacao` | UF do autor na data da última situação. | API da Câmara/Senado |
| `autor_num_partidos` | Número de partidos pelos quais o autor passou. | API da Câmara/Senado |
| `autor_num_ufs` | Número de UFs pelas quais o autor passou. | API da Câmara/Senado |
| `autor_num_mandatos` | Número de mandatos do autor. | API da Câmara/Senado |
| `autor_lideranca_apresentacao` | Booleano, indica se o autor era líder no momento da apresentação. | API da Câmara/Senado |
| `autor_tipo_lideranca_apresentacao`| Tipo de liderança do autor no momento da apresentação. | API da Câmara/Senado |
| `autor_lideranca_situacao` | Booleano, indica se o autor era líder na data da última situação. | API da Câmara/Senado |
| `autor_tipo_lideranca_situacao` | Tipo de liderança do autor na data da última situação. | API da Câmara/Senado |
| `em_coalizao_de_governo_apresentacao` | Booleano, indica se o partido do autor estava na coalizão de governo na data de apresentação. | Coalizões de Octávio Amorim Neto |
| `nome_coalizao_de_governo_apresentacao` | Nome da coalizão de governo na data de apresentação. | Coalizões de Octávio Amorim Neto |
| `composicao_coalizao_de_governo_apresentacao` | Composição da coalizão de governo na data de apresentação. | Coalizões de Octávio Amorim Neto |
| `em_coalizao_de_governo_situacao` | Booleano, indica se o partido do autor estava na coalizão de governo na data da última situação. | Coalizões de Octávio Amorim Neto |
| `nome_coalizao_de_governo_situacao` | Nome da coalizão de governo na data da última situação. | Coalizões de Octávio Amorim Neto |
| `composicao_coalizao_de_governo_situacao` | Composição da coalizão de governo na data da última situação. | Coalizões de Octávio Amorim Neto |
