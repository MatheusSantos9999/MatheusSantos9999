Graduando em **Tecnologia em Inteligência Artificial** na **FATEC Rio Claro** (previsão: dez/2027) e formado no **Técnico em Análise e Desenvolvimento de Sistemas** pela **ETEC** (2025), com foco em **Engenharia Back-End (Python e PostgreSQL)**.

#### Projetos em Destaque
- **[pyledger](https://github.com/MatheusSantos9999/pyledger)** — Motor de transações financeiras (depósitos, transferências e extrato paginado) com ledger contábil imutável, schema PostgreSQL (5 tabelas ACID, 4 índices, 11 testes em PL/pgSQL), domínio puro em Python POO (`Decimal`, `dataclasses` imutáveis, 16 testes unitários) e camada de persistência em **SQLAlchemy 2.0 + `psycopg` 3 + Alembic** (5 models com `lazy="raise"`, lock ordenado `ORDER BY id ASC FOR UPDATE` anti-deadlock, idempotência via `SHA-256` + `SAVEPOINT`, migrations versionadas com `alembic check` sem drift e **14 testes de integração reais no PostgreSQL** — 41 testes no total). *Próximas etapas:* `pytest` e API REST em FastAPI.
- **[Backend-Learning](https://github.com/MatheusSantos9999/Backend-Learning)** — Trilha prática de engenharia back-end com 260+ scripts documentados em Python (13 módulos: Estruturas de Dados, Algoritmos, POO, ABC, polimorfismo, sockets TCP/UDP multithread, hashing PBKDF2 e SQLAlchemy 2.0 completo) e base introdutória em C++.

#### Stack Principal (Aplicada em Código)
- **Linguagens, Algoritmos e Testes:** Python 3 (POO, Estruturas de Dados, Algoritmos, `Decimal`, `dataclasses`, `StrEnum`, `unittest`), SQL, PL/pgSQL (básico)
- **Banco de Dados e ORM:** PostgreSQL (modelagem relacional, `CHECK`/`UNIQUE`/FK, índices, CTEs, Window Functions, transações ACID, `EXPLAIN ANALYZE`), SQLAlchemy 2.0 (`psycopg` 3, Core/ORM, `lazy="raise"`, `FOR UPDATE`, savepoints), Alembic (migrations versionadas, `--autogenerate`, `upgrade`/`downgrade`, `alembic check`)
- **Fundamentos e Ferramentas:** HTTP, JSON, sockets TCP/UDP, idempotência (`SHA-256`), prevenção de deadlock, Git, GitHub

<details>
<summary><strong>English version</strong></summary>

Artificial Intelligence undergraduate at **FATEC Rio Claro** (expected graduation: Dec 2027) and Technical Graduate in **Systems Analysis & Development** (**ETEC**, 2025), focused on **Back-End Engineering (Python & PostgreSQL)**.

#### Featured Projects
- **[pyledger](https://github.com/MatheusSantos9999/pyledger)** — Financial transaction engine (deposits, transfers, and paginated statements) with immutable double-entry ledger, normalized PostgreSQL schema (5 ACID tables, 4 indexes, 11 PL/pgSQL tests), pure Python OOP domain layer (`Decimal`, frozen dataclasses, 16 unit tests), and **SQLAlchemy 2.0 + `psycopg` 3 + Alembic** persistence layer (5 1:1 models with `lazy="raise"`, ordered `SELECT ... FOR UPDATE` anti-deadlock locks, `SHA-256` + `SAVEPOINT` idempotency, versioned migrations verified with zero-drift `alembic check`, and **14 live PostgreSQL integration tests** — 41 automated tests total). *Next milestones:* `pytest` and FastAPI REST API.
- **[Backend-Learning](https://github.com/MatheusSantos9999/Backend-Learning)** — Structured back-end study track with 260+ documented Python scripts across 13 modules (Data Structures, Algorithms, OOP, ABC, polymorphism, multithreaded TCP/UDP sockets, PBKDF2 password hashing, full SQLAlchemy 2.0 tutorial) and introductory C++.

#### Core Stack (Applied in Code)
- **Languages, Algorithms & Testing:** Python 3 (OOP, Data Structures, Algorithms, `Decimal`, `dataclasses`, `StrEnum`, `unittest`), SQL, PL/pgSQL (basics)
- **Database & ORM:** PostgreSQL (relational modeling, `CHECK`/`UNIQUE`/FK constraints, indexing, CTEs, Window Functions, ACID transactions, `EXPLAIN ANALYZE`), SQLAlchemy 2.0 (`psycopg` 3, Core/ORM, `lazy="raise"`, `FOR UPDATE`, savepoints), Alembic (versioned migrations, `--autogenerate`, `upgrade`/`downgrade`, `alembic check`)
- **Fundamentals & Tools:** HTTP, JSON, TCP/UDP sockets, idempotency (`SHA-256`), deadlock prevention, Git, GitHub

</details>

**Contato / Contact:** [LinkedIn](https://www.linkedin.com/in/o-matheus-santos/) · matheusalves4165@gmail.com
