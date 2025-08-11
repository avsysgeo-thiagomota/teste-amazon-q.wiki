# Tentativa 1
## Prompt Inicial

Meu prompt inicial foi:

> *My project is in `"C:\Users\Thiago Mota\Documents\GitHub\teste-amazon-q"`. I want you to analyze the entire project. Split the project into two: a REST API backend using Spring Boot, and a frontend project in Angular.*

---

## Correções e Ajustes

Após esse prompt inicial, alguns pedidos de correção foram necessários. A maioria é como esse prompt:
- [Erro Hibernate](./_prompt_API_localhost_8080_api_receitas_130.md)

Mas há vezes que tenho que passar contexto, regras de negocioou especificidades pra uma correção efetiva.

---

## Backend

O Amazon Q converteu minha autenticação feita via *Java Servlet* para **JWT** de forma satisfatória.
A maior parte dos *endpoints* foi traduzida corretamente para uma REST API.

### Endpoints de Autenticação

* `POST /api/auth/signin` – Login de usuário
* `POST /api/auth/signup` – Registro de usuário
* `POST /api/auth/refresh` – Atualizar token JWT

### Endpoints de Receitas

* `GET /api/receitas` – Obter receitas do usuário (com filtros opcionais)
* `GET /api/receitas/{id}` – Obter receita pelo ID com detalhes
* `POST /api/receitas` – Criar nova receita
* `PUT /api/receitas/{id}` – Atualizar receita
* `DELETE /api/receitas/{id}` – Excluir receita
* `GET /api/receitas/count` – Obter quantidade de receitas do usuário

---

### Problemas com Endpoints de Usuários

Nos *endpoints* de usuários, houve confusão na implementação.
O projeto **não possui** um usuário administrador para gerenciar outros usuários e dados.
Cada usuário cadastrado pode **apenas** visualizar e gerenciar seus próprios dados e configurações, incluindo:

* Criar, editar e excluir receitas
* Alterar senha
* Excluir a própria conta

Dessa forma:

* O *endpoint* `GET /api/usuarios` **não deveria existir**.
* Os *endpoints* `GET /api/usuarios/{id}` e `GET /api/usuarios/me` são redundantes, dado o escopo do sistema.

#### Endpoints Propostos

* `GET /api/usuarios` – **(Erro)** Não deve existir no contexto atual
* `GET /api/usuarios/me` – Perfil do usuário logado (**redundante** em relação a `/usuarios/{id}`)
* `GET /api/usuarios/{id}` – **(Erro)** Não deve permitir acesso a dados de outros usuários
* `PUT /api/usuarios/{id}` – Atualizar perfil do usuário
* `DELETE /api/usuarios/{id}` – Desativar a própria conta

Erro provavelmente seria evitado se eu tivesse detalhado melhor como meu software de fato funcionava. Epecificando melhor suas funcionalidades e regras.

💡 **Possível solução**: Definir claramente quais *endpoints* e operações o sistema precisa, descrevendo as funcionalidades e processos do software para guiar a conversão.

---

### Problemas na Documentação

Ao solicitar documentação dos *endpoints*, o resultado foi **impreciso**.
Houve divergências nos formatos de entrada e saída em alguns casos.

💡 **Forma de evitar no futuro**:
Especificar para a IA:

* O método responsável por cada *endpoint*
* Os objetos de entrada e saída esperados

---

## Frontend

A conversão resultou em um aplicativo Angular que **abre e é funcional** (após alguns ajustes via *prompts* [como nesse exemplo](./_DEBUG_AUTH.md)).
No entanto, ocorreram problemas:

* Não incluía o **token JWT** nas requisições (corrigido manualmente)
* Usava métodos HTTP incorretos (POST, GET, PUT, DELETE) em algumas chamadas
* Criava *endpoints* inexistentes
* Interpretava de forma genérica as estruturas de dados, sem considerar as especificidades do projeto

Quanto ao layout:

* Não manteve equivalência exata ao original
* O resultado ficou visualmente mais agradável, mas distante do design esperado

💡 **Possível solução**: Fornecer *prompts* mais detalhados, descrevendo:

* As funções e dados necessários para cada tela
* Como obter e exibir as informações
* As regras de negócio específicas do sistema

---

## Conclusão

O uso do Amazon Q facilitou bastante a conversão, mas apresentou limitações quando as especificidades do projeto que não foram explicitadas.
Para minimizar ajustes futuros, é essencial fornecer *prompts* ricos em detalhes técnicos, fluxos de uso e regras de negócio.
