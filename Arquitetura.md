# Arquitetura

A macro arquitetura é composta por 2 componentes, uma interface com o usuário e o servidor. A comunicação entre estes será por webservice rest.

1. Interface com o usuário: componente da arquitetura responsável apenas pela interação com o usuário.

2. Servidor: componente da arquitetura responsável pela computação das regras do jogo.

![Arquitetura inicial](http://diatinf.ifrn.edu.br/lib/exe/fetch.php?media=corpodocente:minora:images:games:aliado:arquitetura.jpg)


## Comunicação entre componentes

A comunicação será webservice rest por meio do protocolo HTTP.
Webservice e protocolo HTTP para permitir a comunicação via internet e permissividade dos diversos firewalls.

Rest ao invés de SOAP para permitir maior flexibilidade na troca de mensagens pelas tecnologias envolvidas.
Flexibilidade para a definição no servidor e no consumo no clinete da API.


## Interface com o usuário

Podem ser de vários tipos/tecnologias e por conta disso que não conterá regras a serem implementadas neste macro componente.

Ainda não foi definido por enquanto quais serão as tecnologias a serem usadas neste componente.


## Servidor

### Avaliação de tecnologias

1. Java + Apache Tomcat (JSF) + jUnit 4
    * Tecnologias
        * Oracle Java JDK 8
        * Apache Tomcat 8
        * Eclipse Luna
        * Maven 3
        * ABANDONADO Jersey 1.19
        * JUnit 4
    * Observações
        * ABANDONADO Problema com a instalação da biblioteca Jersey
        * Sugestão, fazer somente com o Servlet e (des)serializando objetos JSON/Java
        * Precisamos de mais detalhes sobre teste unitário
        * Não foi feito o teste unitário da URL
2. ABANDONADO Java + Glassfish + jUnit 4
    * Tecnologias
        * Oracle Java JDK 8
        * Glassfish 4.1
        * Eclipse Luna
        * Eclipse plugin 
    * Observações
        * Se aplica as mesmas situações de Java + Apache Tomcat
3. Javascript (NodeJS)
    * Tecnologias
        * Javascript 8 Google
        * Node.js e NPM
        * Express
        * Mocha
        * Supertest
        * JSHint e JSCS
        * Should JS
    * Observações
        * Próprio node.js é um servidor
        * Precisamos de mais detalhes sobre teste unitário
        * Unit Testing: [Yuri Calistrato](http://www.clock.co.uk/blog/tools-for-unit-testing-and-quality-assurance-in-node-js)
4. PHP + CakePHP 3 + phpUnit
    * Tecnologias
        * Apache 2.4.10 (com extensões ativas: Intl, mbString)
        * PHP 5.6.3
        * CakePHP 3.0.5
    * Observações
        * Precisamos de mais detalhes sobre teste unitário
        * UnitTesting: [@icaroscherma/arqsoft_extras/README.md](https://github.com/icaroscherma/arqsoft_extras/blob/master/README.md)

### Racionalização

#### Método

 1. A equipe levantou as tecnologias conhecidas ou já utilizadas pelos membros;
 2. Uma rodada de apresentações com um projeto exemplo contendo webservice rest e teste unitário;
 3. Levantamento de variáveis para avaliação das tecnologias;
 4. A partir destas variáveis a equipe votaria na(s) tecnologia(s) escolhida(s).

### Variáveis e votação

_Variáveis_
 * Experiência da equipe na tecnologia;
 * Motivação para conhecer nova tecnologia;
 * Tempo de desenvolvimento do projeto: 15 semanas, 3 horas/semana;
 * Ranking de tecnologias utilizadas por empresas;
 * Tecnologias de referência nas avaliações de concursos públicos;
 * Tempo e curva de tempo de aprendizagem da tecnologia.

_Votação_
 1. Node.js 7 votos
 2. Java + Tomcat 4 votos
 3. CakePHP 3 votos