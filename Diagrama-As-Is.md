
![Diagrama AS is drawio (1)](https://github.com/Gianmbraga/QurickLearnFEI/assets/125613344/98002a53-0283-4ca9-bc99-77fdbd0f9be7)

### Melhorias

* Na etapa de "Dúvida sobre o conteúdo" o nosso app irá fornecer traduções / sugestões de traduções
* Se a pergunta do aluno for muito especifica, irá notificar o fornecedor do conteúdo para ele responder ao aluno
* Melhoria na filtragem de conteúdo de acordo com as preferencias do usuário

***

# Diagramas To Be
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

# Caso de Uso: Visualizar Notícias
### Escolher Língua e Tema das Notícias

* Função: Permitir que os usuários escolham a língua e o tema das notícias que desejam visualizar na aplicação.
* Atores: Aluno, Sistema
* Prioridade: Alta
* Pré-condição: O usuário está autenticado no sistema.
* Pós-condição: As preferências de língua e tema do usuário são registradas no sistema.
* Fluxo Principal:

1. O usuário acessa a seção de "Configurações" ou "Preferências" na aplicação.
2. O sistema exibe opções para selecionar a língua desejada das notícias.
3. O usuário seleciona a língua desejada entre as opções fornecidas.
4. O sistema exibe opções para selecionar o tema desejado das notícias.
5. O usuário seleciona o tema desejado entre as opções fornecidas.
6. O sistema registra as escolhas de língua e tema do usuário.

* Fluxo Secundário:

1. N/A (Não há fluxo secundário identificado para este caso de uso).

### Fornecedor Inserir Conteúdo Baseado nas Escolhas do Usuário

* Função: Permitir que o fornecedor insira conteúdo de notícias com base nas escolhas de língua e tema dos usuários.
* Atores: Fornecedor, Sistema
* Prioridade: Alta
* Pré-condição: O fornecedor está autenticado no sistema.
* Pós-condição: O conteúdo de notícias é inserido no sistema e disponibilizado aos usuários com base em suas preferências.
* Fluxo Principal:

1. O fornecedor acessa a seção de "Inserir Conteúdo" ou "Gerenciar Notícias" na aplicação.
2. O sistema exibe opções para selecionar a língua e o tema do conteúdo da notícia a ser inserido.
3. O fornecedor seleciona a língua e o tema adequados para o conteúdo da notícia.
4. O fornecedor insere o conteúdo da notícia relacionado à língua e ao tema selecionados.
5. O sistema registra o conteúdo da notícia e o disponibiliza aos usuários com base em suas preferências.

* Fluxo Secundário:

1. N/A (Não há fluxo secundário identificado para este caso de uso).

### Usuário Receber Notícias Filtradas

* Função: Permitir que os usuários recebam notícias filtradas com base em suas escolhas de língua e tema.
* Atores: Aluno, Sistema
* Prioridade: Alta
* Pré-condição: O usuário está autenticado no sistema e suas preferências de língua e tema estão registradas.
* Pós-condição: O usuário recebe notícias filtradas de acordo com suas preferências.
* Fluxo Principal:

1. O usuário acessa a seção de "Notícias" na aplicação.
2. O sistema identifica as preferências de língua e tema do usuário com base nas escolhas anteriores.
3. O sistema filtra as notícias disponíveis de acordo com as preferências do usuário.
4. O sistema exibe a lista de notícias filtradas para o usuário.
5. O usuário pode ler as notícias filtradas e interagir com elas conforme desejado.

* Fluxo Secundário:

1. N/A (Não há fluxo secundário identificado para este caso de uso).


***
# Requisitos não funcionais

## Desempenho: 
O sistema deve ser responsivo e garantir tempos de carregamento rápidos, especialmente para recursos como jogos e vídeos. Isso inclui a capacidade de lidar com múltiplos acessos simultâneos sem degradação significativa do desempenho.

## Escalabilidade: 
O sistema deve ser capaz de lidar com um aumento no número de usuários sem comprometer o desempenho ou a disponibilidade. Isso pode envolver a implementação de arquiteturas escaláveis e o uso de recursos de computação em nuvem, conforme necessário.

## Segurança: 
O QuickLearn deve garantir a segurança dos dados dos usuários, incluindo informações pessoais e histórico de aprendizado. Isso pode ser alcançado por meio de práticas de codificação segura, criptografia de dados, controle de acesso adequado e proteção contra ataques cibernéticos.

## Disponibilidade: 
O sistema deve estar disponível para os usuários quando necessário, minimizando o tempo de inatividade planejado e não planejado. Isso pode envolver a implementação de redundância de servidores, monitoramento proativo e planos de contingência para lidar com falhas no sistema.

## Usabilidade: 
A interface do usuário deve ser intuitiva e fácil de usar, garantindo que os usuários possam navegar pelo aplicativo com facilidade e sem confusão. Isso inclui a consideração de princípios de design de interface do usuário e feedback dos usuários para melhorias contínuas.

## Compatibilidade: 
O aplicativo deve ser compatível com uma variedade de dispositivos e plataformas, incluindo smartphones, tablets e computadores, bem como diferentes sistemas operacionais como iOS, Android e Windows. Além disso, deve ser compatível com uma variedade de navegadores da web.

## Localização e internacionalização: 
O QuickLearn deve ser projetado para suportar diferentes idiomas e culturas, garantindo que os usuários de diferentes regiões possam usar o aplicativo sem problemas. Isso pode envolver a localização da interface do usuário, suporte a formatos de data e hora específicos do país e a inclusão de conteúdo culturalmente relevante.

## Manutenibilidade: 
O código-fonte do aplicativo deve ser bem organizado e documentado, facilitando a manutenção e a extensão do sistema no futuro. Isso pode incluir a adoção de boas práticas de desenvolvimento de software, como modularização e padrões de codificação consistentes.