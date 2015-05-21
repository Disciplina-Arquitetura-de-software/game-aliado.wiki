# Arquitetura

![Arquitetura inicial](http://diatinf.ifrn.edu.br/lib/exe/fetch.php?media=corpodocente:minora:images:games:aliado:arquitetura.jpg)


## GUI

Ainda não foi definido.


# Servidor

## Avaliação de tecnologias

1. Java + Apache Tomcat (JSF) + jUnit 4
    * Tecnologias
        * Oracle Java JDK 8
        * Apache Tomcat 8
        * Eclipse Luna
        * Maven 3
        * Jersey 1.19
    * Observações
        * Problema com a instalação da biblioteca Jersey
        * Sugestão, fazer somente com o Servlet e (des)serrazinado objetos JSON/Java
        * Precisamos de mais detalhes sobre teste unitário
2. Java + Glassfish + jUnit 4
    * Tecnologias
        * Oracle Java JDK 8
        * Glassfish 4.1
        * Eclipse Luna
        * Eclipse plugin 
    * Observações
        * Se aplica as mesmas situações de Java + Apache Tomcat
3. Javascript + Jasmine
    * Tecnologias
        * Javascript 8 Google
        * Node.js
        * express
    * Observações
        * Próprio node.js é um servidor
        * Precisamos de mais detalhes sobre teste unitário
4. PHP + CakePHP 3 + phpUnit
    * Tecnologias
        * Apache 2.4.10 (com extensões ativas: Intl, mbString)
        * PHP 5.6.3
        * CakePHP 3.0.5
    * Observações
        * Precisamos de mais detalhes sobre teste unitário