## Serviço escolhido do projeto: Resposta de dúvidas

## Métricas

* Vazão de eventos de resposta, média nominal 10.000 RPS (Request Per Second), entrada e saída de dados.
* Tempo de resposta das resposta de dúvidas entre cliente e servidor, média nominal 60ms.
* Quantidade de armazenamento de disco do banco de dados, total de memória 500GB.


## Alertas
### Vazão de eventos de resposta (entrada e saída de dados)
* Acima de 30.0000 RPS, enviar uma mensagem ao time de plantão

### Tempo de resposta das resposta de dúvidas entre cliente e servidor
* Em caso do tempo ser maior ou igual a 120ms, enviar uma mensagem ao time de plantão

### Quantidade de armazenamento de disco do banco de dados
* Capacidade atingida em 70% de armazenamento total, enviar uma mensagem ao time de plantão

## Incidentes

### Vazão de eventos de resposta (entrada e saída de dados)
* Acima de 50.0000 RPS o tempo de resposta do serviço aumenta consideravelmente.

### Tempo de resposta das resposta de dúvidas entre cliente e servidor
* O tempo de resposta sobe para 300ms quando a vazão está acima de 50.000 RPS

### Quantidade de armazenamento de disco do banco de dados
* Capacidade atingida em 90% de armazenamento total gera lentidão ou falta de resposta do banco de dados

## Ação Corretiva
### Vazão de eventos de resposta (entrada e saída de dados)
* Aumentar a escalabilidade do serviço através de mais máquinas virtual

### Tempo de resposta das resposta de dúvidas entre cliente e servidor
* Diminuir a vazão escalando o serviço

### Quantidade de armazenamento de disco do banco de dados
* Aumentar a capaidade de memória de disco no banco de dados

## métricas de negócio

