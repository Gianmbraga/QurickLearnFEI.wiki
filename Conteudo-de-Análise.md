## operações candidatas a serviços a partir do modelo de processo To Be
* Retornar sugestões de tradução
* Enviar notificação (para alunos)
* Filtrar Escolha de Conteúdo
* Filtrar as notícias mais relevantes

## operações candidatas a serviços a partir da análise dos fluxos dos casos de uso
* Escolher língua e o Tema
* Receber as notícias filtradas
* Exibir a tela de dúvidas
* Exibir a tela de "Configurações e Preferências"
* Retornar as línguas disponíveis
* Retornar os temas disponíveis
* Autenticação no sistema

##  Operações candidatas FINAIS a serviço do projeto.
* Retornar sugestões de tradução
* Enviar notificação (para alunos)
* Filtrar Escolha de Conteúdo
* Escolher língua e o Tema

***

## Técnicas de análise das operações candidatas a serviço

## 1. Operações candidatas a serviços a partir do modelo de processo To Be:


| Operação                               | Tipo       |
|----------------------------------------|------------|
| Retornar sugestões de tradução         | Tarefa     |
| Enviar notificação (para alunos)       | Utilitário |
| Filtrar Escolha de Conteúdo            | Tarefa     |
| Filtrar as notícias mais relevantes    | Tarefa     |
| Autenticação no sistema                | Utilitário |

## 2. Operações candidatas a serviços a partir da análise dos fluxos dos casos de uso:

| Operação                                   | Tipo       |
|--------------------------------------------|------------|
| Escolher língua e o Tema                   | Entidade   |
| Receber as notícias filtradas              | Tarefa     |
| Exibir a tela de dúvidas                   | Tarefa     |
| Exibir a tela de "Configurações e Preferências" | Tarefa     |
| Retornar as línguas disponíveis            | Tarefa     |
| Retornar os temas disponíveis              | Tarefa     |
| Autenticação no sistema                    | Utilitário |



## 3. Operações candidatas FINAIS a serviço do projeto:

| Operação                               | Tipo       |
|----------------------------------------|------------|
| Retornar sugestões de tradução         | Tarefa     |
| Enviar notificação (para alunos)       | Utilitário |
| Filtrar Escolha de Conteúdo            | Tarefa     |
| Escolher língua e o Tema               | Entidade   |
| Autenticação no sistema                | Utilitário |

***

## Entidades e suas Relações

### Aluno

| Operação                               | Aplicavel? |
|----------------------------------------|------------|
| Retornar sugestões de tradução         | não        |
| Enviar notificação (para alunos)       | não        |
| Filtrar Escolha de Conteúdo            | não        |
| Escolher língua e o Tema               | sim        |
| Autenticação no sistema                | não        |

### Fornecedor

| Operação                               | Aplicavel? |
|----------------------------------------|------------|
| Retornar sugestões de tradução         | não        |
| Enviar notificação (para alunos)       | não        |
| Filtrar Escolha de Conteúdo            | sim        |
| Escolher língua e o Tema               | sim        |
| Autenticação no sistema                | não        |

## Análise de gaps identificando quais serviços serão desenvolvidos e quais poderão ser reusados

| Operação                               | Classificação                                    |
|----------------------------------------|--------------------------------------------------|
| Retornar sugestões de tradução         | a) Operação realizada por um serviço.            |
| Enviar notificação (para alunos)       | a) Operação realizada por um serviço.            |
| Filtrar Escolha de Conteúdo            | a) Operação realizada por um serviço.            |
| Filtrar as notícias mais relevantes    | a) Operação realizada por um serviço.            |
| Escolher língua e o Tema               | b) Operação realizada parcialmente por um serviço. <br> d) Operação realizada parcialmente por uma aplicação legada. |
| Receber as notícias filtradas          | e) Operação não existente.                      |
| Autenticação no sistema                | a) Operação realizada por um serviço.           |
