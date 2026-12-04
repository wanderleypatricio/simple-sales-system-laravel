# Sistema simples de vendas

Aplicação para cadastro de clientes, produtos e vendas, com SQLite e templates Blade.

## Como explorar o projeto

O manifesto usa Laravel 5.2 e declara PHP a partir de 5.5.9. Escolha um ambiente compatível com as dependências travadas em `composer.lock`.

A configuração de exemplo está em `.env.example`. Consulte `database/` para preparar o banco antes de iniciar a aplicação com Artisan.

## Documentação original

Este projeto é um sistema simples de cadastro de clientes, produtos e vendas.

O objetivo deste projeto é mostrar minhas habilidades no desenvolvimento de sistemas web utilizando Laravel, banco de dados sqlite, template blade e javascript.

Este sistema lista todos os produtos cadastrados na página inicial, na parte superior o usuário tem acesso ao menu onde é possível cadastrar, listar itens cadastrados, editar e deletar dados do cliente, produto, imagens do produto. A parte das encomendas ainda só é possível registar e listar as encomendas.

para utilizar o sistema é necessário ter o composer instalado no computador. Com o composer instalado, baixe o projeto para a máquina no local de sua preferência e descompacte-o em uma pasta. Com o projeto descompactado, abra o terminal, acesse o diretório onde o projeto está localizado e digite o comando composer install, ele irá instalar todas as dependências necessárias para a execução do projeto. Após concluir a instalação, basta digitar o comando php artisa serve e o sistema estará rodando, agora é só acessar o navegador e digitar o endereço localhost:8000.
