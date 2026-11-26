
# Gestão de Consumo de Energia

## Descrição

O projeto Gestão de Consumo de Energia é uma API desenvolvida para cadastrar e consultar informações sobre o consumo de energia de equipamentos e locais, permitindo acompanhar a utilização de energia e identificar possíveis desperdícios.

## Diagrama de Classes

![Diagrama de Classes](docs/diagrama_classes_energia.png)

### MER/DER

![MER/DER](docs/der_energia.png)

## Tecnologias Utilizadas

- Node.js
- Express
- MariaDB
- MySQL2
- Insomnia
- Draw.io

## Passo a Passo para Testar

1. Abra o projeto no terminal.
2. Instale as dependências:

   ```bash
   npm install
   ```

3. Execute o arquivo `db/script.sql` no MariaDB para criar o banco de dados e as tabelas.
4. Confira a conexão com o banco no arquivo `src/db.js`.
5. Inicie o servidor:

   ```bash
   npm run dev
   ```

6. Abra o Insomnia.
7. Realize os testes das rotas da API.

## Prints dos Testes

### Cadastro de Usuário

![Cadastro](docs/testes/cadastrar_usuario_energia.png)

### Login

![Login](docs/testes/login_usuario_energia.png)

### Listagem de Usuários

![Listar](docs/testes/listar_usuario_energia.png)

### Procurar Usuário por ID

![Procurar Usuário](docs/testes/procurar_usuario_por_id.png)

### Alterar Usuário

![Alterar Usuário](docs/testes/alterar_usuario.png)

### Cadastro de Consumo

![Cadastro consumo](docs/testes/cadastrar_consumo.png)

### Listagem de Consumo

![Listar consumo](docs/testes/listar_consumo.png)

### Resumo da Média de Consumo

![Resumo consumo](docs/testes/resumo_consumo.png)

### Deletar Consumo

![Deletar Consumo](docs/testes/deletar_consumo.png)