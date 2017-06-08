Caros, bom dia.

Segue um projeto básico do básico de uma API em PHP:

https://github.com/starcorpgolfieri/php

Nele já utilizamos 2 pacotes:

linio/util (pacote da Linio para testes)
adara-php/mvc (pacote de exemplo criado pelo Petry)

Baixem este projeto no computador na pasta:

C:\repositorygit\starcorpgolfieri\php

Para executarem o projeto no Windows (após realizar a montagem do ambiente windows):

- Configurar IIS para executar o PHP: adicionar o aplicativo: C:\php\71\php-cgi.exe nas configurações de FastCGI do IIS.
- Criar site no IIS e apontar caminho físico para a pasta C:\repositorygit\starcorpgolfieri\php. Colocar uma porta alternativa, como 8081.
- Criar regra no URLRW com a pattern: ^(.*)$ e o Rewrite URL apontado para: index.php

Feito isso, basta rodar o navegador e digitar por exemplo:

http://localhost:8081/api/user/2

Att,
Golfieri
