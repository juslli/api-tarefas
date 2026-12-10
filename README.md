# 📝 API REST de Tarefas

API REST desenvolvida com Java e Spring Boot para gerenciamento de tarefas.

## 🚀 Tecnologias

![Java](https://img.shields.io/badge/Java-17-orange?style=for-the-badge&logo=java)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-3.5-green?style=for-the-badge&logo=spring)
![H2](https://img.shields.io/badge/H2-Database-blue?style=for-the-badge)
![Maven](https://img.shields.io/badge/Maven-Build-red?style=for-the-badge)
![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)

- Java 17
- Spring Boot 3.5.12
- Spring Data JPA e Validation
- Banco H2 em memória (sem configuração externa)
- Maven

## 📌 Endpoints

| Método | Endpoint | Descrição |
|--------|----------|-----------|
| GET | /tarefas | Lista todas as tarefas |
| GET | /tarefas/{id} | Busca tarefa por ID |
| POST | /tarefas | Cria nova tarefa |
| PUT | /tarefas/{id} | Atualiza tarefa |
| PATCH | /tarefas/{id}/concluir | Marca como concluída |
| DELETE | /tarefas/{id} | Deleta tarefa |

## 📦 Como rodar

### Pré-requisitos

- Java 17 ou superior
- Maven (ou use o wrapper `./mvnw` incluído no projeto)

```bash
# Clonar o repositório
git clone https://github.com/juslli/api-tarefas.git

# Entrar na pasta
cd api-tarefas

# Rodar o projeto
./mvnw spring-boot:run
```

A API estará disponível em `http://localhost:8080`.

O console do banco H2 fica em `http://localhost:8080/h2-console` (JDBC URL `jdbc:h2:mem:tarefasdb`, usuário `sa`, sem senha). O banco é em memória e é recriado a cada inicialização.

## 📋 Exemplo de uso

### Criar tarefa
```json
POST /tarefas
{
  "titulo": "Estudar Java",
  "descricao": "Aprender Spring Boot",
  "prazo": "2026-04-01"
}
```

### Resposta
```json
{
  "id": 1,
  "titulo": "Estudar Java",
  "descricao": "Aprender Spring Boot",
  "concluida": false,
  "prazo": "2026-04-01"
}
```

## 📁 Estrutura

```
api-tarefas/
├── pom.xml
└── src/main/java/com/junio/tarefa/
    ├── TarefaApplication.java
    ├── controller/     # Endpoints REST
    ├── entity/         # Modelo da tarefa
    ├── repository/     # Acesso ao banco
    └── service/        # Regras de negócio
```

## 👨‍💻 Autor

Feito por [Junio Gianelli](https://github.com/juslli)

---

## 📄 Licença

Este projeto está sob a licença MIT. Veja o arquivo [LICENSE](./LICENSE) para mais detalhes.
