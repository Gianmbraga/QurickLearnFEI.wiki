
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

![esquema1](https://github.com/Gianmbraga/QurickLearnFEI/assets/125613344/fc9b467f-d7e4-4036-b97a-b5072c8324f5)

Fluxo Principal:
O usuário acessa a seção de "Tirar Dúvidas e Traduções".
O sistema exibe um campo de texto onde o usuário pode digitar sua dúvida ou frase para tradução.
O usuário insere sua dúvida ou frase.
O sistema fornece uma tradução ou resposta à dúvida, se possível, e/ou permite que outros usuários da comunidade respondam.
Fluxo Alternativo: N/A
Pré-condições: O usuário está logado no sistema.
Pós-condições: O usuário recebe uma resposta para sua dúvida ou tradução.



## Explorar Notícias e conteúdo

![Filtros2](https://github.com/Gianmbraga/QurickLearnFEI/assets/125613344/7e6e54b6-0474-48f6-8094-c9a4689f90c7)

Fluxo Principal:
O usuário acessa a seção de "Notícias".
O sistema exibe uma lista de notícias atualizadas no idioma selecionado pelo usuário.
O usuário seleciona uma notícia para ler.
O sistema exibe o conteúdo completo da notícia selecionada.
Fluxo Alternativo: N/A
Pré-condições: O usuário está logado no sistema.
Pós-condições: O usuário lê a notícia selecionada e pode interagir com ela conforme desejado.