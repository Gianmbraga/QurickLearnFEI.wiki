![image](https://github.com/Gianmbraga/QurickLearnFEI/assets/125613344/bb2594aa-7626-44cf-87f7-2a00491d43c2)

***

# Itens de Configuração (ICS)
## **Modelo de Cliente-Servidor para Aplicação Web**

* Autor: Equipe de Desenvolvimento<br>
* Objetivo: Definir a arquitetura de software para a versão web do QuickLearn, utilizando o modelo Cliente-Servidor para garantir uma conexão eficiente e rápida entre o cliente (usuário) e o servidor onde os dados são armazenados.<br>
* Descrição das alterações: Implementação do modelo Cliente-Servidor na aplicação web, permitindo a comunicação e o armazenamento de dados de forma eficaz.<br>
* Responsável pela revisão: Gerente<br>

## **Modelo MVC para Aplicação Móvel**

* Autor: Equipe de Desenvolvimento<br>
* Objetivo: Estabelecer a estrutura de organização do código-fonte para a aplicação móvel do QuickLearn, utilizando o padrão MVC (Model-View-Controller) para separar a lógica de negócio, a apresentação e o controle da aplicação.<br>
* Descrição das alterações: Adoção do modelo MVC na codificação do aplicativo móvel, proporcionando uma melhor organização do código e facilitando futuras atualizações e manutenções.<br>
* Responsável pela revisão: Gerente<br>

## **Recursos Interativos para Engajamento do Usuário**

* Autor: Equipe de Desenvolvimento<br>
* Objetivo: Integrar recursos interativos, como jogos, interação social e conteúdo personalizado, para tornar a experiência de aprendizado do QuickLearn mais envolvente e dinâmica.<br>
* Descrição das alterações: Desenvolvimento e implementação de recursos interativos na plataforma, visando aumentar o engajamento do usuário durante o processo de aprendizado de idiomas.<br>
* Responsável pela revisão: Gerente

# Controle de Alterações
* O controle de alterações está sendo realizada pelo GitHub para manter um histórico caso algo de errado e termos um Backup caso o pior cenário ocorra, fomos fazendo tudo de maneira também manual no DrawIO para gerar os gráficos e fluxos de maneira geral.
Utilizamos o GitHub como nossa plataforma de versionamento de código, permitindo que a equipe colabore de forma eficiente no desenvolvimento de software. Além de controlar as versões do código-fonte, o GitHub oferece recursos como issues, pull requests e revisões de código para facilitar o desenvolvimento colaborativo. O Canva é utilizado para a organização visual de conceitos, fluxos de trabalho e brainstorming. Ele nos ajuda a criar diagramas dentro do DrawIO e outros recursos visuais que auxiliam na compreensão e alinhamento de ideias entre os membros da equipe.

# Controle de Versão
### Versão atual: 1.0 (Primeira versão)

* O controle de versão é uma prática essencial em nosso projeto de desenvolvimento de software. Utilizamos o GitHub como nossa plataforma principal para hospedar nosso código-fonte e gerenciar todas as alterações feitas ao longo do tempo.

* Para nós, atualizações no controle de versão significam registrar e documentar cuidadosamente cada mudança que fazemos no código. Isso inclui adicionar novos recursos, corrigir bugs, melhorar o desempenho e muito mais. Cada vez que fazemos uma atualização, criamos uma nova versão que é armazenada no GitHub, permitindo que nossa equipe acompanhe o histórico completo de alterações.

* Além disso, o controle de versão no GitHub facilita nossa revisão de código. Podemos colaborar de forma eficiente, fornecer feedback e garantir que a qualidade do nosso código seja mantida antes de ser incorporado à base principal.


***


# Calculo de PNAs

## Tirar Dúvidas e Traduções

|                                          | Tipo de interação | Regras de negócio | Entidades | Tipos de Manipulação | Total PNAs |
|------------------------------------------|-------------------|-------------------|-----------|----------------------|------------|
| UC1: Esclarece dúvida sobre o conteúdo   | 6                 | 2                 | 2         | 6                    | 16         |
| UC2: Dúvida sobre o conteúdo de aula     | 6                 | 2                 | 2         | 6                    | 16         |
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

