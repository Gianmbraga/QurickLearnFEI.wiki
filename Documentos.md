# Calculo de PNAs

## Tirar Dúvidas e Traduções

|                                          | Tipo de interação | Regras de negócio | Entidades | Tipos de Manipulação | Total PNAs |
|------------------------------------------|-------------------|-------------------|-----------|----------------------|------------|
| UC1: Esclarece dúvida sobre um conteúdo  | 6                 | 2                 | 2         | 6                    | 16         |
| UC2: Dúvida sobre conteúdo de aula       | 6                 | 2                 | 2         | 6                    | 16         |
|                                          |                   |                   |           |                      | 32         |

## UC1

* Tipo de interação: Simples, Média, Complexa; API, TCP/IP, GUI/Interface Gráfica<br>
Aqui teremos a interação do fornecedor com uma interface gráfica para esclarecer a dúvida recebida, a interface por sua vez irá se conectar ao backend com banco de dados por meio de IP para testes, API com interface gráfica para usuários. <br><br>
* Regras de negócio: Média. 2 a 3 regras<br>
Aqui teremos 2 regras de negócio, a validação de login do fornecedor e a interação verificando se todos os dados por meio do JSON foram enviados<br><br>
* Entidades: Média, 2 a 3 entidades<br>
Teremos 2 entidades, o fornecedor e o aluno com a dúvida<br><br>
* Tipos de Manipulação: Simples, Média e complexa; Ler, excluir, criar e atualizar<br>
Aqui terá 4 tipos de manipulação, será possivel a leitura da dúvida por meio de interface gráfica, excluir a dúvida em caso de erro, criar a resposta referente a dúvida para ser enviada para o aluno e atualizar ela com a resposta do fornecedor.<br><br>
## UC2:

* Tipo de interação: Simples, Média, Complexa; API, TCP/IP, GUI/Interface Gráfica<br>
Aqui teremos a interação do usuário com uma interface gráfica para digitar a sua dúvida, a interface por sua vez irá se conectar ao backend com banco de dados por meio de IP para testes, API com interface gráfica para usuários. <br><br>
* Regras de negócio: Média. 2 a 3 regras<br>
Aqui teremos 2 regras de negócio, a validação de login do usuário e a interação verificando se todos os dados por meio do JSON foram enviados<br><br>
* Entidades: Média, 2 a 3 entidades<br>
Teremos 2 entidades, o aluno e o fornecedor do conteúdo<br><br>
* Tipos de Manipulação: Simples, Média e complexa; Ler, excluir, criar e atualizar<br>
Aqui terá 4 tipos de manipulação, será possivel a leitura da dúvida por meio de interface gráfica, excluir a dúvida em caso de erro, criar a dúvida para ser enviada para o fornecedor e atualizar ela com a resposta do fornecedor.<br><br>

## Explorar Notícias e conteúdo

|                                                        | Tipo de interação | Regras de negócio | Entidades | Tipos de Manipulação | Total PNAs |
|--------------------------------------------------------|-------------------|-------------------|-----------|----------------------|------------|
| UC1: Escolher a Língua e o Tema                        | 6                 | 2                 | 2         | 3                    | 13         |
| UC2: Fornecer o conteúdo baseado na escolha no usuário | 6                 | 2                 | 2         | 6                    | 16         |
| UC3: Receber as notícias filtradas                     | 6                 | 1                 | 2         | 3                    | 12         |
|                                                        |                   |                   |           |                      | 41         |

## UC1

* Tipo de interação: Simples, Média, Complexa; API, TCP/IP, GUI/Interface Gráfica<br>
Aqui teremos a interação do fornecedor com uma interface gráfica escolher a lígua e o tema, a interface por sua vez irá se conectar ao backend com banco de dados por meio de IP para testes, API com interface gráfica para usuários. <br><br>
* Regras de negócio: Média. 2 a 3 regras<br>
Aqui teremos 2 regras de negócio, a validação de login do fornecedor e a interação verificando se todos os dados por meio do JSON foram enviados<br><br>
* Entidades: Média, 2 a 3 entidades<br>
Teremos 2 entidades, o fornecedor e o alunox<br><br>
* Tipos de Manipulação: Complexa; atualizar<br>
Aqui serão mostradas as línguas disponíveis para o usuário, logo sempre que uma língua nova for adicionada será atualizado para o usuaário escolher.<br><br>

## UC2

* Tipo de interação: Simples, Média, Complexa; API, TCP/IP, GUI/Interface Gráfica<br>
Aqui teremos a interação do fornecedor com uma interface gráfica escolher a lígua e o tema, a interface por sua vez irá se conectar ao backend com banco de dados por meio de IP para testes, API com interface gráfica para usuários. <br><br>
* Regras de negócio: Média. 2 a 3 regras<br>
Aqui teremos 2 regras de negócio, a validação de login do fornecedor e a interação verificando se todos os dados por meio do JSON foram enviados<br><br>
* Entidades: Média, 2 a 3 entidades<br>
Teremos 2 entidades, o fornecedor e o aluno<br><br>
* Tipos de Manipulação: Simples, Média e complexa; Ler, excluir, criar e atualizar<br>
O forncedor ira ler as línguas disponíveis para fornceder conteúdo, assim podendo criar, excluir e atualizar o seu conteúdo.<br><br>

## UC3

* Tipo de interação: Simples, Média, Complexa; API, TCP/IP, GUI/Interface Gráfica<br>
Aqui teremos a interação do fornecedor com uma interface gráfica escolher a lígua e o tema, a interface por sua vez irá se conectar ao backend com banco de dados por meio de IP para testes, API com interface gráfica para usuários. <br><br>
* Regras de negócio: Simples. 1 regra<br>
Aqui teremos 1 regras de negócio, a validação de login do aluno<br><br>
* Entidades: Média, 2 a 3 entidades<br>
Teremos 2 entidades, o fornecedor e o aluno<br><br>
* Tipos de Manipulação: Complexa; Atualizar<br>
As notícias serão atualizadas conforme forem publicadas, logo estarão sendo constantemente atualizadas.<br><br>

***

## Calculando o valos dos PUCs usando o valor do DA=23

## Tirar Dúvidas e Traduções
|                                          | Tipo de interação | Regras de negócio | Entidades | Tipos de Manipulação | Total PNAs | Coeficiente | PA | DA | PUC                  |
|------------------------------------------|-------------------|-------------------|-----------|----------------------|------------|-------------|----|----|----------------------|
| UC1: Esclarecer dúvida sobre um conteúdo | 6                 | 2                 | 2         | 6                    | 16         | 1           | 16 | 23 | 10,222...            |
| UC2: Dúvida sobre conteúdo de aula       | 6                 | 2                 | 2         | 6                    | 16         | 1           | 16 | 23 | 10.222...            |
|                                          |                   |                   |           |                      |            |             |    |    | Total PUC: 20,444... |

## Explorar Notícias e conteúdo
|                                                        | Tipo de interação | Regras de negócio | Entidades | Tipos de Manipulação | Total PNAs | Coeficiente | PA | DA | PUC                    |
|--------------------------------------------------------|-------------------|-------------------|-----------|----------------------|------------|-------------|----|----|------------------------|
| UC1: Escolher a Língua e o Tema                        | 6                 | 2                 | 2         | 3                    | 13         | 1           | 13 | 23 | 8,305...               |
| UC2: Fornecer o conteúdo baseado na escolha no usuário | 6                 | 2                 | 2         | 6                    | 16         | 1           | 16 | 23 | 10,222...              |
| UC3: Receber as notícias filtradas                     | 6                 | 1                 | 2         | 3                    | 12         | 1           | 12 | 23 | 7,666...               |
|                                                        |                   |                   |           |                      |            |             |    |    | Total PUC: 26,19444... |

# Esforço, prazo e custo: 

1. ## Para Tirar Dúvidas e Traduções
* Esforço: 20,444 horas
* Prazo: 0,851 dias
* Custo: $1.431,08
2. ## Para Explorar Notícias e Conteúdo
* Esforço: 26,194 horas
* Prazo: 1,085 dias
* Custo: $1.833,58

