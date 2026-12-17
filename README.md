# Lista de Tarefas

Aplicação web para organizar tarefas do dia a dia, feita com Angular. Permite adicionar, editar, concluir e excluir tarefas em uma interface simples e direta.

## Imagens da aplicação

| Tela inicial | Adicionando uma tarefa | Lista de tarefas |
| :---: | :---: | :---: |
| ![Tela inicial com a lista vazia](docs/images/01-tela-inicial.png) | ![Campo de texto com uma nova tarefa digitada](docs/images/02-adicionando-tarefa.png) | ![Lista com três tarefas pendentes e uma concluída](docs/images/03-lista-de-tarefas.png) |

**Confirmação antes de excluir**

![Mensagem pedindo confirmação para excluir uma tarefa](docs/images/04-confirmacao-exclusao.png)

## Funcionalidades

- Adicionar uma tarefa digitando o texto e pressionando **Enter** (textos vazios são ignorados).
- Editar uma tarefa diretamente na lista.
- Marcar uma tarefa como concluída: o texto fica riscado e o item vai para o fim da lista.
- Excluir uma tarefa pelo ícone da lixeira, com confirmação.
- Excluir todas as tarefas de uma vez, com confirmação.
- Sugerir a exclusão quando o texto de uma tarefa é apagado.
- Manter as tarefas salvas no navegador (`localStorage`), mesmo após recarregar a página.
- Quebrar automaticamente a linha de tarefas com texto longo.

## Tecnologias utilizadas

- [Angular](https://angular.io/) 15
- [TypeScript](https://www.typescriptlang.org/) 4.9
- [RxJS](https://rxjs.dev/) 7.8
- SCSS
- [Jasmine](https://jasmine.github.io/) e [Karma](https://karma-runner.github.io/) para testes unitários

## Como executar

Pré-requisitos: [Git](https://git-scm.com/) e [Node.js](https://nodejs.org/) com npm. O Angular 15 suporta oficialmente o Node.js 14.20, 16.13 ou 18.10 (ou versões posteriores dessas mesmas linhas).

```bash
git clone https://github.com/LucasCordeiroSERAFIM/ListadeTarefasAngular.git
cd ListadeTarefasAngular
npm install
npm start
```

Depois, acesse <http://localhost:4200>.

Se a porta 4200 já estiver em uso, escolha outra:

```bash
npm start -- --port 4201
```

### Outros comandos

| Comando | O que faz |
| --- | --- |
| `npm run build` | Gera a versão de produção na pasta `dist/` |
| `npm test` | Executa os testes unitários |

## Demonstração online

Ainda não disponível. Por enquanto, siga as instruções acima para executar o projeto localmente.
