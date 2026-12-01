<p align="center">
  <img src="https://raw.githubusercontent.com/Strong-Eye/strong-eye/main/public/assets/icon/logo.png" alt="Logo do Strong Eye" width="320">
</p>

<h1 align="center">Strong Eye — Scripts Python</h1>

<p align="center">
  Coleta de dados dos radares e pipeline de dados na AWS (raw → trusted → client), com previsão de carga.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.x-3776AB?logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/AWS-Lambda%20%7C%20S3-FF9900?logo=amazonaws&logoColor=white" alt="AWS">
  <img src="https://img.shields.io/badge/pandas-150458?logo=pandas&logoColor=white" alt="pandas">
  <img src="https://img.shields.io/badge/NumPy-013243?logo=numpy&logoColor=white" alt="NumPy">
  <img src="https://img.shields.io/badge/MySQL-4479A1?logo=mysql&logoColor=white" alt="MySQL">
</p>

<p align="center">
  <b>Projeto do 2º semestre do Bacharelado em Ciência da Computação — SPTech</b>
</p>

---

## 📖 Sobre

Este repositório reúne os **scripts Python** do **Strong Eye**, sistema de monitoramento contínuo do hardware de radares eletrônicos (CPU, RAM, Disco e Rede). Ele cobre duas etapas do projeto:

1. **Coletor**: roda na máquina do radar, captura as métricas de hardware e envia os CSVs para a AWS.
2. **Pipeline de dados (AWS Lambda)**: recebe os CSVs, limpa, enriquece com os limites cadastrados no banco, gera as previsões e expõe os resultados por API.

O projeto é dividido em repositórios separados:

| Repositório | Descrição |
| --- | --- |
| [**strong-eye**](https://github.com/Strong-Eye/strong-eye) | Aplicação web: API Node.js, banco de dados e dashboards |
| [**java-integration-service**](https://github.com/Strong-Eye/java-integration-service) | Serviço Java que lê as leituras no S3, gera alertas, envia e-mails e abre chamados no Jira |
| **python-scripts** (este) | Coletor e pipeline de dados na AWS |

## 🧱 Arquitetura

```
 Radar
   │  strong_eye_writer.py (coletor)
   ▼
 Lambda de ingestão (lambda_local2raw)  ── valida o token (x-api-key)
   ▼
 S3  raw/        (bronze)   CSVs como chegaram do radar
   │  etl_silver.py
   ▼
 S3  trusted/    (silver)   CSVs limpos + limites de alerta/chamado vindos do MySQL
   │  etl_gold.py
   ▼
 S3  client/     (gold)     JSONs por empresa: leitura e previsão
   │  api_get_dados.py (API Gateway + Lambda)
   ▼
 Aplicação web (strong-eye)  →  dashboards de previsão
```

Os nomes dos prefixos (`raw/`, `trusted/`, `client/`) são os padrões do código e podem ser trocados por variáveis de ambiente.

## 📁 Estrutura do repositório

```
python-scripts/
├── coletor/                    # Roda na máquina do radar
│   ├── strong_eye_writer.py    # Coletor principal (login, cadastro do radar e envio dos CSVs)
│   ├── strong_eye_reader.py    # Protótipo local: grava as métricas em ./csv/
│   ├── requirements.txt
│   └── .env.example
├── lambdas/                    # Funções AWS Lambda
│   ├── lambda_local2raw.py     # Ingestão: recebe o CSV e grava em raw/
│   ├── etl_silver.py           # raw/ → trusted/
│   ├── etl_gold.py             # trusted/ → client/ (JSONs de leitura e previsão)
│   ├── api_get_dados.py        # API que devolve o JSON mais recente
│   └── requirements.txt
├── .gitignore
└── README.md
```

## 🛰️ Coletor (`coletor/`)

### `strong_eye_writer.py`

Programa interativo de terminal que:

1. faz **login** na API do Strong Eye com a conta da empresa;
2. identifica a máquina pelo **UUID da placa** (PowerShell no Windows; `/sys/class/dmi/id/product_uuid` no Linux, que exige `sudo`);
3. **valida** se o radar já está cadastrado e, se não estiver, faz o **cadastro** (modelo, endereço via CEP/ViaCEP, KM) e define os **parâmetros** (valor mínimo e máximo) de CPU, RAM, Disco e Rede;
4. inicia a **coleta contínua**: a cada 10 segundos registra CPU, RAM, Disco, rede (bytes enviados e vazão), total de processos/threads e os 30 processos com mais threads;
5. a cada 5 coletas, envia o CSV do lote para a Lambda de ingestão.

> ⚠️ **Simulação de carga:** para fins de demonstração, o coletor aumenta aleatoriamente as leituras de CPU, RAM e Disco conforme o horário, simulando picos de movimento (manhã, fim de tarde) e multas. Os valores de produção real devem ser lidos sem essa etapa.

Os CSVs usam `;` como separador e 12 colunas:

```
maquina;uuid;cpu;ram;disco;bytes_enviados_inicio;bytes_enviados_fim;intervalo_seg;total_processos;total_threads;top_processos;data_hora
```

### `strong_eye_reader.py`

Protótipo local e mais simples: pergunta o nome do radar, coleta 5 amostras de CPU, memória, disco e rede e grava em `./csv/<radar>.csv`. A pasta `csv/` precisa existir antes da execução. Não faz parte do fluxo com a AWS.

### Como executar

Requisitos: Python 3 e acesso à API do Strong Eye ([repositório principal](https://github.com/Strong-Eye/strong-eye)) rodando.

```bash
cd coletor
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt

cp .env.example .env             # preencha os valores
python strong_eye_writer.py
```

Variáveis do `.env`:

| Variável | Descrição |
| --- | --- |
| `IP_API` | Endereço da API Node.js do Strong Eye |
| `PORTA_API` | Porta da API (padrão do projeto: `3333`) |
| `LAMBDA_URL` | URL da Lambda de ingestão |
| `LAMBDA_TOKEN` | Token enviado no cabeçalho `x-api-key` |

## ☁️ Pipeline na AWS (`lambdas/`)

Cada arquivo expõe uma função `lambda_handler`. Ao criar a função na AWS, use `<nome_do_arquivo>.lambda_handler` como handler (por exemplo, `etl_silver.lambda_handler`).

Como `pandas`, `numpy` e `mysql-connector-python` não vêm no runtime do Lambda, empacote-os em uma **layer** ou na imagem da função. O `boto3` já está disponível. As funções `etl_silver` e `etl_gold` ignoram o conteúdo do evento, então podem ser disparadas por agendamento ou manualmente.

| Função | O que faz |
| --- | --- |
| `lambda_local2raw` | Recebe o CSV por HTTP, confere o token e grava em `raw/<nome>`. Responde `401` se o token for inválido. |
| `etl_silver` | Lê todos os CSVs de `raw/`, padroniza colunas, converte tipos, descarta linhas inválidas, calcula `rede_mbps` e junta os limites de **alerta** e de **chamado** de cada componente (consultados no MySQL). Grava um CSV por empresa em `trusted/`. |
| `etl_gold` | Lê `trusted/` e gera, por empresa, dois JSONs em `client/empresa_<id>/`: `leitura_*.json` (últimas leituras, histórico, processos e processos zumbi) e `previsao_*.json` (previsão de 14 dias). |
| `api_get_dados` | Devolve o JSON mais recente de uma empresa, do tipo `leitura` ou `previsao`. |

### Variáveis de ambiente das Lambdas

| Variável | Usada em | Padrão | Descrição |
| --- | --- | --- | --- |
| `BUCKET_NAME` | todas | — | Bucket S3 do projeto (obrigatória) |
| `TOKENS` | `lambda_local2raw` | — | JSON com os tokens aceitos no `x-api-key` (obrigatória) |
| `PREFIXO_ENTRADA` | `etl_silver` / `etl_gold` | `raw/` / `trusted/lei` | Onde ler os arquivos |
| `PREFIXO_SAIDA` | `etl_silver` / `etl_gold` / `api_get_dados` | `trusted/` / `client/` / `client/` | Onde gravar (ou, na API, onde buscar) |
| `DB_HOST`, `DB_USER`, `DB_PASSWORD` | `etl_silver` / `etl_gold` | — | Conexão com o MySQL (obrigatórias) |
| `DB_NAME` | `etl_silver` / `etl_gold` | `strong_eye` | Nome do banco |
| `LATITUDE`, `LONGITUDE` | `etl_gold` | `-23.7145`, `-46.4132` | Local usado na previsão do tempo |
| `HORIZONTES` | `etl_gold` | `14` | Dias à frente na previsão |
| `MIN_DIAS_HISTORICO` | `etl_gold` | `2` | Mínimo de dias de histórico para prever |

### API de dados

O `api_get_dados` espera os parâmetros de caminho `empresa_id` e `tipo` (`leitura` ou `previsao`). A aplicação web consome as rotas `/empresas/{id}/leitura` e `/empresas/{id}/previsao`.

Resposta de exemplo:

```json
{
  "empresa_id": 1,
  "tipo": "previsao",
  "ultima_atualizacao": "2026-12-01T18:30:00+00:00",
  "dados": [ { "id_radar": 12, "cpu": { "...": "..." } } ]
}
```

Códigos de erro: `400` (empresa ou tipo inválido), `404` (nenhum JSON encontrado) e `500` (erro interno).

### Como a previsão funciona

1. Calcula a **média diária** de cada componente (CPU, RAM, Disco e Rede) nos últimos 30 dias.
2. Ajusta uma **regressão linear** (`numpy.polyfit`) sobre esse histórico.
3. Projeta os próximos **14 dias**, sem valores abaixo de 0 e, para CPU, RAM e Disco, limitados a 100%.
4. Informa a **confiabilidade** (R² da regressão) e se o dia previsto **estoura o valor de alerta** do radar (`estourou_alerta`).
5. Anexa a cada dia a **previsão do tempo** (temperatura, umidade e probabilidade de chuva) da API [Open-Meteo](https://open-meteo.com/). Se a API estiver fora do ar, a previsão segue sem os dados de clima.

## 🛠️ Tecnologias

Python, pandas, NumPy, psutil, boto3, requests, python-dotenv, mysql-connector-python, AWS Lambda, Amazon S3 e Open-Meteo.

## 👥 Equipe

- Guilherme Polizello
- Jhenifer Tavares
- Matheus Rosa
- Matheus Gonçalves
- Nicholas Visentini
- Rafaela Fukuda

---

<p align="center">Projeto do 2º semestre do Bacharelado em Ciência da Computação — <b>SPTech (São Paulo Tech School)</b>.</p>
