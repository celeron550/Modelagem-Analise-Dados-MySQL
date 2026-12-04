# Modelagem e Análise de Dados com MySQL

Projeto de **modelagem, consulta e análise de banco de dados** com dados de músicas do Spotify. O repositório reúne o modelo relacional no MySQL, scripts de carga e consulta em Python e um **dashboard interativo em Streamlit** para explorar, analisar e manipular os dados.

## Funcionalidades

O dashboard (`dashboard.py`) possui cinco telas:

| Tela | Descrição |
|------|-----------|
| **Visão Geral** | Explora as tabelas `Artista`, `Album`, `Musica` e `Avaliacao_Musica`, com os nomes relacionados via JOIN (limite de 100 registros) |
| **Estatísticas de Artistas** | Gráfico com o Top 10 artistas por popularidade média das faixas |
| **Gerenciar Músicas (CRUD)** | Inserir nova música, atualizar popularidade e remover música |
| **Visualizar Avaliações** | Lista os comentários e notas da comunidade |
| **Nova Avaliação** | Permite avaliar uma faixa (nota de 0 a 10 e comentário), selecionando ou cadastrando um usuário |

## Modelo de dados

Banco: `engenharia_musica`

```
Artista ──< Album ──< Musica ──< avaliacao_musica >── usuario
```

- **Artista**: dados do artista (`artist_name`, ...)
- **Album**: pertence a um artista (`id_artista`), com `album_name` e `release_date`
- **Musica**: pertence a um álbum (`id_album`), com `track_name`, `duration_ms`, `explicit` e `track_popularity`
- **usuario**: `username` e `email` únicos, com data de cadastro
- **avaliacao_musica**: nota (1 a 5) e comentário de um usuário sobre uma música. Cada usuário avalia uma música uma única vez (`UNIQUE (id_usuario, id_musica)`).

## Estrutura do repositório

| Arquivo | Função |
|---------|--------|
| `dashboard.py` | Aplicação Streamlit |
| `backup_engenharia_musica.sql` | Dump do banco `engenharia_musica` |
| `criar_usuario.sql` | Cria as tabelas `usuario` e `avaliacao_musica` |
| `importar_dados.py` | Carrega `spotifydataset.csv` na tabela bruta `dataset_bruto` |
| `consultas.py` | Consultas SQL de análise em Python |
| `exemplo.py` | Exemplo de uso |
| `spotifydataset.csv` | Dataset original do Spotify |
| `spotify_dataset.db` | Versão do dataset em arquivo de banco |
| `requirements.txt` | Dependências Python |

## Como executar


### Execução local

Pré-requisitos: Python 3.10+ e MySQL 8.

1. Instale as dependências:

   ```bash
   python -m venv .venv
   source .venv/bin/activate   # Windows: .venv\Scripts\activate
   pip install -r requirements.txt
   ```

2. Crie o banco e restaure o backup:

   ```bash
   mysql -u root -p -e "CREATE DATABASE IF NOT EXISTS engenharia_musica"
   mysql -u root -p engenharia_musica < backup_engenharia_musica.sql
   mysql -u root -p engenharia_musica < criar_usuario.sql
   ```

3. Inicie o dashboard:

   ```bash
   streamlit run dashboard.py
   ```

### Importar o dataset bruto (opcional)

Para recriar a tabela `dataset_bruto` a partir do CSV:

```bash
python importar_dados.py
```
# ENGENHARIA DE SOFTWARE

# Plataforma de Catálogo, Avaliações e Análise Musical (MySQL + FastAPI)

---

## Arquitetura do Sistema

O projeto separa a carga analítica (OLAP) da operação transacional (OLTP) em dois bancos de dados relacionais no MySQL, integrados por uma API RESTful:

1. **`db_analise_musica` (Data Warehouse / Análise Exploratória):**
   - Armazena o dataset histórico do Spotify (`faixas_spotify`) e seus atributos acústicos (*danceability*, *energy*, *valence*, *tempo*, *popularity*, entre outros).
   - Alimenta os endpoints analíticos de correlação de áudio, ritmo por álbum e rankings de artistas, além das análises de evolução musical.
2. **`db_app_musica` (Banco Transacional da Aplicação):**
   - Gerencia usuários (`Usuarios`), catálogo de músicas (`Musicas`), avaliações (`Avaliacoes`) e auditoria automática (`Log_Avaliacoes`).
   - Implementa integridade referencial, restrições de unicidade por usuário/música e a **trigger de auditoria (`trg_auditoria_avaliacao`)**, que registra automaticamente o histórico (`nota_antiga` e `nota_nova`) sempre que uma avaliação é atualizada.
3. **Backend (`backend/`):**
   - API REST construída com **FastAPI**, **PyMySQL** e **SQLAlchemy Core**.
   - Utiliza **transações atômicas** (`with get_engine().begin() as conn:`) na camada de rotas para operações de escrita (`POST`, `PUT`, `PATCH`, `DELETE`), garantindo rollback automático em caso de falha e propagação fiel de integridade (`404 Not Found`, `409 Conflict`, `422 Unprocessable Entity`).
   - Autenticação e proteção de rotas baseadas em **JWT (JSON Web Tokens)**.
4. **Frontend (`frontend/`):**
   - Interface web interativa desenvolvida em **Streamlit** para navegação no catálogo, registro de avaliações e visualização dos indicadores e rankings analíticos.

---

## Estrutura de Diretórios

```text
Modelagem-Analise-Dados-MySQL/
├── database/
│   ├── 01_schema_analise.sql      # Criação do banco db_analise_musica e tabelas analíticas
│   ├── 02_dados_spotify.sql       # Carga inicial dos dados musicais do Spotify
│   └── 03_schema_app.sql          # Criação do banco db_app_musica, tabelas, seeds e trigger de auditoria
├── backend/
│   ├── app/
│   │   ├── main.py                # Ponto de entrada da aplicação FastAPI e registro dos routers
│   │   ├── core/                  # Carregamento de variáveis (.env), engine SQLAlchemy e segurança JWT
│   │   ├── schemas/               # Contratos e validações Pydantic (entrada e saída)
│   │   ├── repositories/          # Consultas SQL parametrizadas (Catálogo, Avaliações, Auth, Analytics)
│   │   └── routers/               # Endpoints REST, controle transacional atômico e tratamento de erros HTTP
│   ├── tests/
│   │   ├── test_api.py            # Testes idempotentes de saúde, catálogo, avaliações e analytics
│   │   ├── test_auth.py           # Testes de cadastro, login JWT e proteção de rotas (401)
│   │   └── test_avaliacoes.py     # Testes de CRUD, integridade (201, 404, 409, 422) e trigger de auditoria
│   └── requirements.txt           # Dependências Python do backend
├── frontend/                      # Aplicação interativa em Streamlit (integrada via feat/frontend-streamlit)
└── README.md                      # Documentação do projeto

Pré-requisitos
Python 3.10+ (testado em Python 3.12)
MySQL Server 8.0+
Git


Como Executar o Projeto Localmente

1. Clonar o repositório

git clone [https://github.com/celeron550/Modelagem-Analise-Dados-MySQL.git](https://github.com/celeron550/Modelagem-Analise-Dados-MySQL.git)
cd Modelagem-Analise-Dados-MySQL

2. Configurar os Bancos de Dados no MySQL
Certifique-se de que o serviço do MySQL esteja ativo e execute os scripts SQL na ordem abaixo para criar os schemas, popular os dados e registrar a trigger de auditoria:

mysql -u root -p < database/01_schema_analise.sql
mysql -u root -p < database/02_dados_spotify.sql
mysql -u root -p < database/03_schema_app.sql

3. Configurar o Ambiente Virtual e Variáveis de Ambiente
Entre na pasta backend/, crie o ambiente virtual .venv e instale as dependências:

cd backend
python3 -m venv .venv
source .venv/bin/activate   # No Windows (PowerShell): .\.venv\Scripts\Activate.ps1
pip install -r requirements.txt

Crie o arquivo .env dentro de backend/ (ignorado pelo Git) com as credenciais do seu MySQL local:

DB_HOST=localhost
DB_PORT=3306
DB_USER=root
DB_PASSWORD=sua_senha_mysql
DB_ANALISE_NAME=db_analise_musica
DB_APP_NAME=db_app_musica
JWT_SECRET_KEY=troque_esta_chave_secreta_em_producao_256bits
JWT_ALGORITHM=HS256
JWT_EXPIRE_MINUTES=60


4. Iniciar o Backend (FastAPI)
Ainda dentro de backend/ com o .venv ativado:

uvicorn app.main:app --reload

API Base: http://127.0.0.1:8000

Documentação Interativa (Swagger UI): http://127.0.0.1:8000/docs
5. Iniciar o Frontend (Streamlit)
Com o backend em execução, abra um segundo terminal na raiz do projeto e inicie a interface Streamlit:

cd frontend
source ../backend/.venv/bin/activate
streamlit run app.py


Testes Automatizados
A suíte de testes utiliza pytest e TestClient conectados diretamente ao MySQL real, validando autenticação JWT, CRUD transacional, restrições de integridade (404, 409, 422) e o disparo automático da trigger trg_auditoria_avaliacao na tabela Log_Avaliacoes. Todos os testes utilizam identificadores únicos (uuid) para execução idempotente.

cd backend
pytest -v
```





## Licença

Distribuído sob a licença MIT. Veja o arquivo [LICENSE](LICENSE).
