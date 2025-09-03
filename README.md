# backend-python-workout-api

Autor: Pedro Allas

## Descrição

API Assíncrona de Academia (WorkoutAPI) desenvolvida com FastAPI, SQLAlchemy assíncrono e PostgreSQL. O projeto segue arquitetura modular e inclui recursos avançados como paginação, filtros, tratamento de exceções e respostas customizadas.

### Principais Funcionalidades
- Cadastro, listagem, atualização e remoção de atletas, categorias e centros de treinamento
- Paginação (limit/offset) com fastapi-pagination
- Filtros por query parameters (nome, cpf)
- Relacionamentos entre entidades
- Tratamento de exceções específicas (IntegrityError)
- Respostas customizadas para endpoints

### Estrutura do Projeto
```
backend-python-workout-api/
├── .env
├── requirements.txt
├── README.md
└── workout_api/
    ├── __init__.py
    ├── main.py
    ├── routers.py
    ├── configs/
    ├── contrib/
    ├── atletas/
    ├── categorias/
    └── centros_treinamento/
```

### Como rodar
1. Instale as dependências:
   ```bash
   pip install -r requirements.txt
   ```
2. Configure o banco PostgreSQL e ajuste o arquivo `.env`.
3. Execute a API:
   ```bash
   python -m uvicorn workout_api.main:app --reload
   ```
4. Acesse a documentação automática em [http://localhost:8000/docs](http://localhost:8000/docs)

### Repositório
[https://github.com/pedroallas/backend-python-workout-api](https://github.com/pedroallas/backend-python-workout-api)
