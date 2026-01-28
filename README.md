# Projeto Escola utilizando DAO - Javca + JBDC

este projeto foi desenvolvido para demonstrar na prática como funciona a **arquitetura em camadas** utilizando **Java** e **MySQL**, aplicando o padrão **DAO(Data Access Object)**.
O sistema permite cadastrar alunos e listar alunos armazenando em um banco de dados.

---

## Objetivos do Projeto 

- Separar responsabilidades no código
- Demonstrar a comunicação entre Java e Banco de dados
- Aplicar boas práticas como:
- DAO
- Model
- Factory de Conexão
- Evitar SQL Injection
- Facilitar a manuntenção e solução de sistema
---

## Estrutura do Projeto

<img width="288" height="184" alt="image" src="https://github.com/user-attachments/assets/61bb4656-55f4-48fc-80a2-f05014515757" />

---

# Descrição das Camadas 💻
- Main (app)

  responsável por:

- Interagir com o usuário via console

- Receber dados

- Chamar o DAO para salvar e listar alunos

- Não contém SQL, apenas regras de fluxo de aplicação

  Aluno (model)

- Representa a tabela alunos do banco de dados.

  Contém:

- Atributos (id, nome)

- Construtores

- Getters e Setters
