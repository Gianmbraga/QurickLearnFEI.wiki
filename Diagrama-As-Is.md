
![Diagrama AS is drawio (1)](https://github.com/Gianmbraga/QurickLearnFEI/assets/125613344/98002a53-0283-4ca9-bc99-77fdbd0f9be7)

### Melhorias

* Na etapa de "Dúvida sobre o conteúdo" o nosso app irá fornecer traduções / sugestões de traduções
* Se a pergunta do aluno for muito especifica, irá notificar o fornecedor do conteúdo para ele responder ao aluno
* Melhoria na filtragem de conteúdo de acordo com as preferencias do usuário

### Diagrama To Be dúvidas
![diagramaDuvidas](https://github.com/Gianmbraga/QurickLearnFEI/assets/125613344/613e7c0d-4206-4798-81ca-bdb8ad47b33e)

## Detalhamento de Tarefas

Tarefa 1 <br>
Nome: Tirar dúvida sobre uma aula<br>
Dados de Entrada: Palavra ou texto com dúvida<br>
Detalhamento: A aplicação irá traduzira palavra de dúvida ou Enviar notificação de dúvida para o fornecedor<br>
Dados de Saída: Palavra ou texto com dúvida<br>

***
Tarefa 2<br>
Nome: Retornar sugestão de tradução<br>
Dados de Entrada: Palavra<br>
Detalhamento: retorna a palavra traduzida para o aluno<br>
Dados de Saída: Palavra traduzida<br>

***
Tarefa 3<br>
Nome: Enviar notificação sobre a dúvida para o fornecedor<br>
Dados de Entrada: Texto com a dúvida do aluno<br>
Detalhamento: envia notificação com a dúvida relativa do aluno<br>
Dados de Saída: notificação com o texto de dúvida<br>

***

Tarefa 4<br>
Nome: Esclarecer dúvida para o aluno<br>
Dados de Entrada: notificação com o texto de dúvida<br>
Detalhamento: envia explicação para o aluno<br>
Dados de Saída: explicação em texto para o aluno<br>

***
Tarefa 5<br>
Nome: Enviar notificação para o aluno<br>
Dados de Entrada: explicação em texto para o aluno<br>
Detalhamento: envia notificação com a explicação para o aluno<br>
Dados de Saída: notificação com a explicação em texto para o aluno<br>

***
Tarefa 6<br>
Nome: Consumir o conteúdo<br>
Dados de Entrada: palavra traduzida<br>
Detalhamento: usuário visualiza a resposta com a tradução correta ou notificação de resposta do fornecedor<br>
Dados de Saída: palavra traduzida



***

### Diagrama To Be filtragem de conteúdo / notícias
![image](https://github.com/Gianmbraga/QurickLearnFEI/assets/125613344/1aeec35d-b38d-47d6-8467-946ae36af921)

## Detalhamento de Tarefas


***

Tarefa 1 <br>
Nome: Escolher a língua e o tema<br>
Dados de Entrada: Língua e tema<br>
Detalhamento: o Aluno irá escolhe a língua e o tema que deseja da notícia<br>
Dados de Saída: Língua e tema<br>

***
Tarefa 2<br>
Nome: Filtra a escolha de conteúdo<br>
Dados de Entrada: Língua e tema<br>
Detalhamento: Filtra as noticias disponíveis<br>
Dados de Saída: Língua e tema<br>

***
Tarefa 3<br>
Nome: Envia Escolha do Usuário<br>
Dados de Entrada: Língua e tema<br>
Detalhamento: envia a escolha filtrada para o fornecedor<br>
Dados de Saída: Língua e tema<br>

***

Tarefa 4<br>
Nome: Fornecer conteúdo baseado na escolha do usuário<br>
Dados de Entrada: Língua e tema<br>
Detalhamento: fornece o conteúdo para o usuário com base em suas preferencias<br>
Dados de Saída: lista de notícias<br>

***
Tarefa 5<br>
Nome: Filtrar notícias mais relevantes<br>
Dados de Entrada: lista de noticias<br>
Detalhamento: com base nas escolhas do usuário, a aplicação irá filtrar as notícias<br>
Dados de Saída: lista de notícias filtradas<br>

***
Tarefa 6<br>
Nome: Receber as Notícias Filtradas<br>
Dados de Entrada: lista de notícias filtradas<br>
Detalhamento: Recebe as notícias filtradas e as exibe para o usuário<br>
Dados de Saída: N/A


***


# Especificação de Casos de Uso
## Tirar Dúvidas e Traduções

![Diagrama AS is drawio](https://github.com/Gianmbraga/QurickLearnFEI/assets/125613344/948d0f7d-37e8-488d-9980-b59cc870d294)

## Casos de Uso: 

### 1) Tirar Dúvidas e Traduções

* Função: Permitir que os usuários tirem dúvidas sobre uma aula ou obtenham traduções de palavras ou frases.
* Atores: Aluno, Sistema
* Prioridade: Alta
* Pré-condição: O usuário está autenticado no sistema.
* Pós-condição: O usuário recebe uma resposta para sua dúvida ou tradução, se possível.
* Fluxo Principal:

1. O usuário acessa a seção de "Tirar Dúvidas e Traduções" na aplicação.
2. O sistema exibe um campo de texto onde o usuário pode inserir sua dúvida ou frase para tradução.
3. O usuário insere sua dúvida ou frase no campo de texto.
4. O sistema processa a entrada do usuário.
5. O sistema envia a dúvida ao fornecedor
6. O fornecedor / comunidade responde a dúvida
7. O sistema processa a entrada do fornecedor /comunidade e envia para o usuário

* Fluxo Secundário:

4.1. O sistema fornece uma resposta rápida como sugestão de tradução
4.2. O usuário recebe a tradução e verifica se é plausível, se não retorna ao fluxo pricipal


### 2) Esclarecer Dúvida sobre o conteúdo

* Função: Forncedor responder as dúvidas em relação o conteúdo fornecido
* Atores: Sistema, Fornecedor
* Prioridade: Alta
* Pré-condição: O sistema está com a dúvida do usuário 
* Pós-condição: O usuário recebe uma resposta para sua dúvida ou tradução
* Fluxo Principal:

1. O Sistema envia a dúvida para o fornecedor
2. O fornecedor esclarece a dúvida em relação ao conteúdo para o sistema
3. O sistema processa a mensagem do fornecedor e a envia para o usuário
4. O usuário recebe a resposta do sistema

* Fluxo Secundário:

1. N/A (Não há fluxo secundário identificado para este caso de uso).

## Explorar Notícias e conteúdo

![Filtros2](https://github.com/Gianmbraga/QurickLearnFEI/assets/125613344/7e6e54b6-0474-48f6-8094-c9a4689f90c7)

Caso de Uso: Visualizar Notícias

* Função: Permitir que os usuários visualizem e leiam notícias na aplicação.
* Atores: Aluno, Sistema
* Prioridade: Alta
* Pré-condição: O usuário está autenticado no sistema.
* Pós-condição: O usuário lê a notícia selecionada e pode interagir com ela conforme desejado.
* Fluxo Principal:

1. O usuário acessa a seção de "Notícias" na aplicação.
2. O sistema exibe uma lista de notícias atualizadas no idioma selecionado pelo usuário.
3. O usuário examina a lista de notícias disponíveis.
4. O usuário seleciona uma notícia específica da lista para ler.
5. O sistema exibe o conteúdo completo da notícia selecionada para o usuário.
6. O usuário lê a notícia selecionada.

* Fluxo Secundário:

N/A (Não há fluxo secundário identificado para este caso de uso).