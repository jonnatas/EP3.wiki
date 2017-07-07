# Instruções de instalação.
Para a instalação do Angular é necessário instalar alguns componentes, sendo eles: Node, Typescript e Angular CLI. 
## Node
Os passos para a instalação do Node encontram-se presentes neste link [Node](https://nodejs.org/en/download/), após a instalação do node o NPM, Node Package Manager (Gerenciador de Pacotes do Node) já estará disponível e será possível instalar os outros componentes através do NPM.

## Typescript
O typescript sendo um Javascript um pouco mais encorpado que facilitará a vida do desenvolvedor em alguns aspectos, para instalar digite:
 
> npm install -g typescript

## Angular CLI

O CLI Angular é uma ferramenta de interface de linha de comando, que cria, gerencia e executar uma variedade de tarefas de desenvolvimento, como teste, agrupamento e implantação.

> npm install -g @angular/cli

# Contextualização da tecnologia
O Angular 4, é uma evolução do angular 2, o qual foi reescrito em relação ao Angular 1 e não existiu um versão 3, Essas nomenclaturas tendem a se tornarem menos relevantes, uma vez que o angular pretende fazer atualizações a cada 6 meses e é desejável que esta categorização se torne menos relevante, e o Angular passe a ser tratado somente como Angular, como acontece com o Node, React, Vue etc.

O Angular é um Framework open-source mantido pelo Google, que utiliza alguns dos principais conceitos para aumentar a produtividade no desenvolvimento Web, em aplicações que rodam no dentro do navegador do cliente, sendo que o Angular já foi desenvolvido pensando para que o desenvolvedor escreva a menor quantidade de código possível, isto ocorre em parte pelo fato do Angular ser orientado a components. 

O angular é dividido 8 principais blocos, Components, Diretivas, Roteamento, Serviços, Template, Metadata, Data Binding e Injeção de dependência.

![Modulos](http://i.imgur.com/GUN2fEK.png)
[Fonte](https://www.youtube.com/watch?v=tPOMG0D57S0&index=1&list=PLGxZ4Rq3BOBoSRcKWEdQACbUCNWLczg2G)

Demonstração da comunicação da arquitetura disponível na documentação do Angular
![arquitetura](https://angular.io/generated/images/guide/architecture/overview2.png)
[Fonte](https://angular.io/guide/architecture)

# Hello World
Criar um novo projeto
> ng new my-app

Iniciar o servidor
> cd my-app
> ng serve --open

Vamos editar nosso primeiro componente, abrir o arquivo "src/app/app.component.ts", editar o parâmetro  de titulo

export class AppComponent {
  title = 'Meu primeiro exemplo';
}
O aplicativo atualiza automaticamente.


# Todo app.
Essa secção apresenta um tutorial feito no angular, sobre um aplicativo de galeria de imagens.
Criamos um novo projeto
> ng new gallery

Para iniciar o servidor utiliza-se
> ng server
Caso queira abrir a página no navegador
> ng server -o

Abra o arquivo index.html, e você vera uma linha contendo um app-root isso é um seletor, que pode ser configurado no arquivo app.component.ts

### index.html
`<body>`
  `<app-root>Loading...</app-root>`
`</body>`

### app.component.ts

`import { Component } from '@angular/core';`

`@Component({`
  `selector: 'app-root',`
  `templateUrl: './app.component.html',`
  `styleUrls: ['./app.component.css']`
`})`
`export class AppComponent {`
  `title = 'Gallery works!';`
`}`


# ReStructuredText (ReST).