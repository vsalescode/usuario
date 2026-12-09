# Agendador de Tarefas: serviço de usuário

Microsserviço responsável pelo cadastro e pela autenticação dos usuários do [Agendador de Tarefas](https://github.com/vsalescode/bff-agendador-tarefas). Guarda os dados no PostgreSQL, criptografa as senhas com BCrypt e emite o token JWT usado pelos outros serviços.

## Funcionalidades

- Cadastro de usuário com validação de e-mail, senha mínima de 6 caracteres e e-mail único
- Login com Spring Security, devolvendo um token JWT (HS256) válido por 1 hora
- Busca, atualização e remoção do usuário
- Endereços e telefones vinculados ao usuário (relação um-para-muitos)
- Erros de negócio convertidos em `400`, `401`, `404` e `409`

## Tecnologias

Java 17, Spring Boot 4, Spring Security, Spring Data JPA, PostgreSQL, JJWT, Lombok e Gradle.

## Rodando localmente

Pré-requisitos: Java 17 e PostgreSQL com um banco chamado `db_usuario`.

```powershell
git clone https://github.com/vsalescode/usuario.git
cd usuario
.\gradlew.bat bootRun
```

A conexão com o banco fica em `src/main/resources/application.properties`; ajuste usuário e senha para o seu PostgreSQL. As tabelas são criadas pelo Hibernate (`ddl-auto=update`). O serviço sobe na porta `8080`.

## Uso

| Método | Rota | Autenticação | Descrição |
|---|---|---|---|
| `POST` | `/usuario` | pública | Cadastra um usuário |
| `POST` | `/usuario/login` | pública | Devolve `Bearer <token>` |
| `GET` | `/usuario?email=` | token | Busca um usuário pelo e-mail |
| `PUT` | `/usuario` | token | Atualiza o usuário do token |
| `DELETE` | `/usuario/{email}` | token | Remove um usuário |
| `POST` | `/usuario/endereco` | token | Adiciona um endereço ao usuário do token |
| `PUT` | `/usuario/endereco?id=` | token | Atualiza um endereço |
| `POST` | `/usuario/telefone` | token | Adiciona um telefone ao usuário do token |
| `PUT` | `/usuario/telefone?id=` | token | Atualiza um telefone |

Exemplo de cadastro:

```powershell
Invoke-RestMethod -Method Post http://localhost:8080/usuario -ContentType 'application/json' -Body '{
  "nome": "Ana Souza",
  "email": "ana@exemplo.com",
  "senha": "123456",
  "enderecos": [{ "rua": "Rua A", "numero": "10", "cidade": "São Paulo", "estado": "SP", "cep": "01000-000" }],
  "telefones": [{ "ddd": "11", "numero": "999990000" }]
}'
```

## Testes

Ainda não há testes automatizados. O CI no GitHub Actions compila o projeto em cada pull request para a `master`.

## Decisões de projeto

- **Sessão stateless:** a API não guarda sessão; cada requisição traz o token JWT, validado por um filtro antes do filtro padrão do Spring Security.
- **Senha nunca em texto puro:** a senha é criptografada com BCrypt antes de chegar ao banco.
- **DTOs na borda:** o controller recebe e devolve DTOs, e um conversor isola as entidades JPA da API.

## Limitações e próximos passos

- Testes automatizados
- Senha do banco e chave do JWT vindas de variáveis de ambiente, em vez de fixas no código
- Migrations versionadas (Flyway) no lugar do `ddl-auto=update`
- Validação declarativa com Bean Validation
