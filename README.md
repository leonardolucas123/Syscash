# Syscash

Sistema web de controle financeiro desenvolvido como atividade/projeto de estudo. Permite o cadastro e a consulta de contas a pagar e a receber, favorecidos, categorias e usuários, com tela de login.

## Funcionalidades (pelo código)

- Login de usuário (`login.php`, `validar.php`)
- Cadastro, edição, exclusão e consulta de contas a pagar e a receber
- Cadastro de favorecidos, categorias e usuários
- Geração de relatório em PDF com a biblioteca FPDF (pasta `fpdf/`)
- Manual do usuário em PDF (`ManualUsuarioSysCash.pdf`)

## Tecnologias

- PHP
- JavaScript
- HTML e CSS (Bootstrap em `css/` e `js/`)
- MySQL (script de criação em `Banco de Dados/`, conexão em `conexao.php`)

## Como rodar

1. Instale um servidor local com PHP e MySQL (por exemplo, XAMPP ou WAMP).
2. Importe o script da pasta `Banco de Dados/` no MySQL.
3. Ajuste as credenciais em `conexao.php`.
4. Coloque os arquivos na pasta do servidor web e acesse `index.php` pelo navegador.

## O que aprendi

- CRUD completo em PHP com banco de dados MySQL
- Autenticação de usuário com sessões
- Organização de um sistema web em páginas de cadastro, consulta e edição
- Geração de PDF a partir de dados do sistema
