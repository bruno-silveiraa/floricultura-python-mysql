# Floricultura — Python e MySQL

## Objetivo

Exercício da disciplina de Banco de Dados - C07, com o objetivo de integrar uma aplicação Python a um banco de dados MySQL utilizando o padrão DAO.

## Tecnologias utilizadas

- Python 3.12
- MySQL
- MySQL Workbench
- Visual Studio Code
- MySQL Connector Python

## Funcionalidades

- Inserir uma planta.
- Listar todas as plantas.
- Buscar plantas por espécie.
- Atualizar o preço de uma planta.
- Remover uma planta pelo ID.
- Calcular o valor total do estoque.

## Como executar

1. Execute o arquivo `floricultura.sql` no MySQL Workbench.
2. Configure a conexão no arquivo `connection_dao.py`.
3. Crie e ative o ambiente virtual Python.
4. Instale as dependências com `pip install -r requirements.txt`.
5. Execute `python main.py`.

## Resultados

Todas as seis funções foram implementadas e testadas com sucesso. Os oito resultados apresentados pelo programa corresponderam aos valores esperados no enunciado, incluindo o valor final do estoque de R$ 1.705,00.

## Autor

Bruno Silveira — GEC - 2176.