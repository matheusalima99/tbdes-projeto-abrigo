# Sistema de Gestão Operacional de Abrigo de Animais

Projeto final da disciplina de Tópicos e Bancos de Dados (UFSCar - 2026), desenvolvido para centralizar o cadastro de pessoas, animais resgatados e processos de adoção utilizando PostgreSQL e Python.

## Autores
- Lucas Mattos de Oliveira (824580)
- Luiz Henrique Carlson Ferreira (822652)
- Matheus Araújo Lima (822352)

## Ambiente e Versões Utilizadas
- **Sistema Operacional:** Ubuntu 22.04 LTS (WSL2) / Windows 11
- **Docker:** 27.x
- **Docker Compose:** v2.29.x
- **PostgreSQL:** 16 (imagem oficial `postgres:16`)
- **Python:** 3.11 (`psycopg2-binary==2.9.9`)

## Estrutura do Repositório
- `bd/01_ddl.sql`: Criação das tabelas, restrições (`UNIQUE`, `CHECK`, `FOREIGN KEY`), `VIEW` e `TRIGGER`.
- `bd/02_dml.sql`: Carga inicial de dados de teste.
- `app/main.py`: Aplicação CLI em Python integrada ao PostgreSQL.
- `app/Dockerfile`: Definição da imagem da aplicação Python.
- `app/requirements.txt`: Dependências Python do projeto.
- `docker-compose.yml`: Orquestração dos contêineres da aplicação e do banco de dados.

## Guia de Execução e Operação (Docker Compose)

### 0. Clonar o repositório

Para obter o projeto, execute:

```bash
git clone https://github.com/matheusalima99/tbdes-projeto-abrigo.git
cd tbdes-projeto-abrigo
```

### 1. Iniciar os contêineres

Constrói a imagem da aplicação, cria o volume `pgdata`, inicializa o banco de dados e sobe os serviços em segundo plano:

```bash
docker compose up -d --build
```

### 2. Acompanhar os logs

Para visualizar os logs de todos os serviços em tempo real (pressione `Ctrl + C` para sair da visualização):

```bash
docker compose logs -f
```

Para acompanhar apenas os logs do banco de dados ou da aplicação:

```bash
docker compose logs -f db
```

```bash
docker compose logs -f app
```

### 3. Acessar e executar a aplicação CLI

Com os contêineres em execução, abra o menu interativo do sistema em Python:

```bash
docker compose exec -it app python main.py
```

### 4. Verificar a conexão com o PostgreSQL

Confirme se o contêiner `abrigo_postgres` está com status `healthy`:

```bash
docker compose ps
```

Teste a disponibilidade do servidor PostgreSQL:

```bash
docker compose exec db pg_isready -U abrigo_user -d abrigo_db
```

O comando retorna `accepting connections` quando o banco está pronto.

Caso queira abrir o terminal interativo `psql`:

```bash
docker compose exec -it db psql -U abrigo_user -d abrigo_db
```

### 5. Encerrar os contêineres

Para parar e remover os contêineres, mantendo o volume de dados intacto:

```bash
docker compose down
```

Caso queira apagar também os volumes e limpar completamente o banco para uma nova inicialização:

```bash
docker compose down -v
```

**Atenção:** o segundo comando remove os dados persistidos no volume `pgdata`.

### 6. Reiniciar o ambiente preservando os dados

Para reiniciar os serviços sem remover o volume:

```bash
docker compose restart
```

Outra possibilidade é derrubar os contêineres e subi-los novamente, preservando o volume:

```bash
docker compose down
docker compose up -d
```

### 7. Ordem de Execução Manual dos Scripts SQL

Na execução via Docker Compose, o diretório `./bd` é mapeado para `/docker-entrypoint-initdb.d`, e o PostgreSQL executa os scripts automaticamente em ordem alfabética na primeira criação do volume.

Caso seja necessário executar os scripts manualmente em uma instância local do PostgreSQL, respeite rigorosamente a seguinte ordem:

**1º - `bd/01_ddl.sql` (Obrigatório executar primeiro):**

Cria a estrutura das tabelas (Pessoa, Animal e Adocao), as restrições de integridade (`PRIMARY KEY`, `FOREIGN KEY`, `UNIQUE` e `CHECK`), a VIEW (`vw_animais_disponiveis`) e a TRIGGER de validação de adoção.

**2º - `bd/02_dml.sql` (Executar em seguida):**

Insere os registros iniciais de pessoas, animais em diferentes status e o histórico inicial de adoções, acionando as regras definidas no passo anterior.

**Exemplo de execução manual via psql (instância local):**

```bash
psql -U abrigo_user -d abrigo_db -f bd/01_ddl.sql
```

```bash
psql -U abrigo_user -d abrigo_db -f bd/02_dml.sql
```

**Execução manual via Docker:**

```bash
docker compose exec -T db psql -U abrigo_user -d abrigo_db -f /docker-entrypoint-initdb.d/01_ddl.sql
```

```bash
docker compose exec -T db psql -U abrigo_user -d abrigo_db -f /docker-entrypoint-initdb.d/02_dml.sql
```

**Observação:** Os scripts de inicialização são executados automaticamente apenas na primeira inicialização do banco de dados, quando o volume está vazio. Caso o volume `pgdata` já contenha dados, os scripts não serão executados novamente. Para recriar o banco do zero e executar os scripts novamente, utilize `docker compose down -v`, lembrando que esse procedimento apagará os dados persistidos.
