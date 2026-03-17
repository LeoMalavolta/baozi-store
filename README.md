# Baozi Store - API REST

API REST para controle de clientes, produtos e pedidos da Baozi Store.

## Tecnologias
- Java 17
- Spring Boot 3.2.5
- Spring Data JPA
- H2 Database (em memória)
- Maven

## Como Executar

1. Certifique-se de ter o Java 17+ e Maven instalados
2. Na raiz do projeto, execute:
   ```
   mvn spring-boot:run
   ```
3. A API estará disponível em: `http://localhost:8080`
4. Console H2: `http://localhost:8080/h2-console`
   - JDBC URL: `jdbc:h2:mem:baozidb`
   - User: `sa`
   - Password: (vazio)

## Estrutura do Projeto

```
com.baozistore
├── BaoziStoreApplication.java    (classe principal)
├── model/
│   ├── Cliente.java              (entidade Cliente)
│   ├── Produto.java              (entidade Produto)
│   └── Pedido.java               (entidade Pedido)
├── repository/
│   ├── ClienteRepository.java
│   ├── ProdutoRepository.java
│   └── PedidoRepository.java
└── controller/
    ├── ClienteController.java
    ├── ProdutoController.java
    └── PedidoController.java
```

## Endpoints

### Cliente (`/clientes`)
| Método | URL              | Descrição          |
|--------|------------------|--------------------|
| POST   | /clientes        | Criar cliente      |
| GET    | /clientes        | Listar todos       |
| GET    | /clientes/{id}   | Buscar por ID      |
| PUT    | /clientes/{id}   | Atualizar cliente  |
| DELETE | /clientes/{id}   | Deletar cliente    |

### Produto (`/produtos`)
| Método | URL              | Descrição          |
|--------|------------------|--------------------|
| POST   | /produtos        | Criar produto      |
| GET    | /produtos        | Listar todos       |
| GET    | /produtos/{id}   | Buscar por ID      |
| PUT    | /produtos/{id}   | Atualizar produto  |
| DELETE | /produtos/{id}   | Deletar produto    |

### Pedido (`/pedidos`)
| Método | URL              | Descrição          |
|--------|------------------|--------------------|
| POST   | /pedidos         | Criar pedido       |
| GET    | /pedidos         | Listar todos       |
| GET    | /pedidos/{id}    | Buscar por ID      |
| PUT    | /pedidos/{id}    | Atualizar pedido   |
| DELETE | /pedidos/{id}    | Deletar pedido     |

---

## Exemplos de Requests no Postman

### 1. Criar Cliente (POST /clientes)
```json
{
    "nome": "Aluno4423824",
    "clienteDesde": "2026-03-17"
}
```

### 2. Criar Produto (POST /produtos)
```json
{
    "nome": "Baozi de Carne",
    "preco": 8.50,
    "estoque": true
}
```

### 3. Criar Pedido (POST /pedidos)
```json
{
    "clienteId": 1,
    "produtoId": 1,
    "quantidade": 5
}
```

### 4. Listar Todos (GET)
- GET `http://localhost:8080/clientes`
- GET `http://localhost:8080/produtos`
- GET `http://localhost:8080/pedidos`

### 5. Buscar por ID (GET)
- GET `http://localhost:8080/clientes/1`
- GET `http://localhost:8080/produtos/1`
- GET `http://localhost:8080/pedidos/1`

### 6. Deletar (DELETE)
- DELETE `http://localhost:8080/clientes/1`
- DELETE `http://localhost:8080/produtos/1`
- DELETE `http://localhost:8080/pedidos/1`
