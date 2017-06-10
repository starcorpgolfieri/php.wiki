# TREINAMENTO PARA LINIO

## 1.	Perfil Profissional:

* Linkedin:
* GitHub:

## 2.	Pré-requisitos:
* English
* Object Oriented Programming (Concept)
* PHP (Language)
* Git (VCS)
* SQL (Language)
* S.O.L.I.D. (concept)
* TDD in PHPUnit (Unit Testing Tool)
* Composer (Dependency Management Tool)
* Dependency Injection (Concept)
* HTML (Language)
* HTTP (Networking Protocol)
* Two Factor Authentication
* JIRA

## 3.	Criar as seguintes pastas:

* C:\php\71 – PHP repository
* C:\cmder – Cmder repository
* C:\repositorygit – GIT repository

## 4.	Montar ambiente Windows:
* PHP 7.1.5 (Language): https://secure.php.net/downloads.php
* PHP Unit: https://phpunit.de
* PHPStorm EAP (Development IDE): https://confluence.jetbrains.com/display/PhpStorm/PhpStorm+Early+Access+Program
* Cmder (Console Emulator): http://cmder.net/
* Composer (Dependency Manager for PHP): https://getcomposer.org/download/
* Git for Windows: https://git-for-windows.github.io/
* TortoiseGit (Client for Git): https://tortoisegit.org/download/
* IIS (WebServer on Windows): https://technet.microsoft.com/en-us/library/hh994592(v=ws.11).aspx
* IIS Rewrite (Powerful rules to implement URLs on IIS): https://www.iis.net/downloads/microsoft/url-rewrite

#4.1 Montar ambiente Linux
* PHP 7.1.5 (Language):https://askubuntu.com/questions/856793/upgrade-to-the-specific-php-7-1-from-php-7-0-in-ubuntu-16-04
* PHPStorm EAP (Development IDE): https://confluence.jetbrains.com/display/PhpStorm/PhpStorm+Early+Access+Program
http://www.edivaldobrito.com.br/ide-phpstorm-no-linux/
* Composer (Dependency Manager for PHP): https://pt.stackoverflow.com/questions/118467/como-instalar-o-composer-globalmente-no-linux
* Cycligent (client for GIT): https://www.cycligent.com/git-tool

#4.2 Configurar PHPUnit
* Após download do arquivo phpunit.phar (para phpunit-*.*.*.phar, renomeie removendo a versão da nomenclatura), salve  arquivo na raiz do php instalada e com sua variável de ambiente definida (ver instrução 5).
* Abra o Cmder e execute os seguintes comandos:

    cd C:\<RAIZ PHP>  
    echo @php "%~dp0phpunit.phar" %* > phpunit.cmd  
    phpunit --version 

* Você deverá receber a seguinte mensagem: **PHPUnit *.*.* by Sebastian Bergmann and contributors.**

## 5.	Instrução:

* Após todas as instalações definir a seguinte variável de ambiente:
* Name: XDEBUG_CONFIG
* Value: idekey=PHPSTORM
* Editar a variável de ambiente PATH e acrescentar o seguinte VALUE: C:\PHP\71
* Após todas as instalações e configurações abrir o Cmder e digitar os seguintes comandos:
* php -v (para conferir se o PHP está funcionando corretamente)
* composer --version (para conferir a versão do composer)
* composer g require psy/psysh:@stable (para instalar todas as dependências)

## 6.	Outros:

* PHP The Right Way (PHP Best Practices): http://br.phptherightway.com/
* PHP Fig (PHP community): http://www.php-fig.org/
* Packagist (The PHP Package Repository): https://packagist.org/
* Laracasts (Visual learner): https://laracasts.com/lessons?skill=3&difficulty=beginner
* https://www.hackerrank.com

