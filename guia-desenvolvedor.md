# Guia do Desenvolvedor

## Primeiros passos

O que fazer para iniciar o desenvolvimento neste projeto:

1. Instalar o [node.js](http://nodejs.org)
2. Testar a instalação do node.js: ```node --version```
3. Instalar o utilitário [npm](https://www.npmjs.com)
4. Testar a instalação do npm: ```npm --version```
5. Instalar o Git (existem diversos softwares para isso, eu prefiro o utilitário de linha de comando [https://git-scm.com](https://git-scm.com))
6. Clonar o repositório de código do projeto: ```git clone https://github.com/Disciplina-Arquitetura-de-software/game-aliado.git```
8. Instalar o nodemon ```npm install nodemon -g```
9. Baixar os pacotes necessários para executar o projeto: ```npm install```
10. Agora pode se divertir codificando :D

## Testando o ambiente

1. Iniciar o servidor, em um terminal (1) executar ```npm run-script servidor```
2. Testar o código-fonte, em um terminal (2) executar  ```npm test```

 
## Como trabalhar com o GIT

Como fazer para trabalhar com o GIT (qual o fluxo de trabalho):

1. Atualizar o código local (branch master) a partir do servidor
1. Verificar qual o issue irá trabalhar
1. Criar um branch local para isso (issue#número, exemplo issue#6)
1. Codificar e resolver o issue
1. Adicionar os arquivos ao Git
1. Comitar as modificações, colocando no comentário o que foi feito, qual o issue, e quais arquivos modificados
1. Atualizar o código local (branch master) a partir do servidor
1. Fazer merge com o código desenvolvido
1. Publicar o código local no servidor

Usando linha de comando:

1. ```git pull``` no diretório do projeto
1. Página do projeto, sessão [issues](https://github.com/Disciplina-Arquitetura-de-software/game-aliado/issues)
1. ```git checkout -b issue#6```, lembrando que 6 é o número referente ao issue
1. Usar um editor de texto, código-fonte ou qualquer coisa para modificar os arquivos
1. ```git add dir/subdir/arquivo1 arquivo2 arquivo2```, lembre de colocar os diretórios
1. ```git commit```, será aberto um arquivo com editor de texto padrão do sistema. Coloque comentários como definido acima!!!
1. ```git checkout master``` e ```git pull```
1. ```git merge issue#6```, lembre que o número 6 é um exemplo
1. ```git push origin master```

## Sites utilizados para aprendizado das tecnologias envolvidas

* node.js: [Mixu's Node Book](http://book.mixu.net/node/index.html)
* [mocha](http://mochajs.org)
* [should.js](http://shouldjs.github.io/)