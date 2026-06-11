# API de Produtos

API REST desenvolvida com FastAPI, SQLAlchemy e PostgreSQL para gerenciamento de produtos.

## Subir os bancos com Docker

Execute o comando abaixo para iniciar os bancos PostgreSQL de desenvolvimento e testes:

```bash
docker-compose up -d
```

Verificar containers em execução:

```bash
docker ps
```

## Executar os testes

Para executar todos os testes:

```bash
python -m pytest -v
```

## Executar os testes com cobertura

```bash
python -m pytest --cov=main --cov-report=term-missing
```

## Resultado Obtido

Saída esperada da execução dos testes:

```text
=========================================================== test session starts ===========================================================
collected 12 items

tests/test_produtos.py::test_listar_vazio PASSED
tests/test_produtos.py::test_criar_produto PASSED
tests/test_produtos.py::test_produto_aparece_na_listagem PASSED
tests/test_produtos.py::test_buscar_por_id PASSED
tests/test_produtos.py::test_buscar_id_inexistente PASSED
tests/test_produtos.py::test_deletar_produto PASSED
tests/test_produtos.py::test_deletar_e_confirmar PASSED
tests/test_produtos.py::test_deletar_inexistente PASSED
tests/test_produtos.py::test_payload_invalido[payload0] PASSED
tests/test_produtos.py::test_payload_invalido[payload1] PASSED
tests/test_produtos.py::test_payload_invalido[payload2] PASSED
tests/test_produtos.py::test_banco_isolado PASSED

====================================================== 12 passed ======================================================
```

Resultado da cobertura:

```text
Name      Stmts   Miss  Cover
---------------------------------------
main.py      55      4    93%
---------------------------------------
TOTAL        55      4    93%
```

## Isolamento dos Testes

O projeto utiliza um banco PostgreSQL exclusivo para testes, executando na porta 5433.

A fixture `client` definida em `conftest.py` realiza as seguintes etapas:

1. Cria todas as tabelas utilizando:

```python
Base.metadata.create_all(bind=engine_test)
```

2. Substitui a conexão principal pela conexão de testes através de:

```python
app.dependency_overrides[get_db] = override_get_db
```

3. Executa o teste utilizando um `TestClient`.

4. Remove todas as tabelas ao final do teste utilizando:

```python
Base.metadata.drop_all(bind=engine_test)
```

Dessa forma cada teste inicia com um banco limpo, sem dados deixados por execuções anteriores, garantindo isolamento total entre os testes.