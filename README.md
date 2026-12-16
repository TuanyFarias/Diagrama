# Diagrama

## Arquitetura e Fluxo de Fila de Compra

O diagrama abaixo ilustra o funcionamento da fila de espera baseada em eventos (Kafka), o escalonamento automático de pods via Helm e o mecanismo de controlo de capacidade (circuit breaker) via CronJob:

```mermaid
flowchart TD
    %% Infraestrutura e Entrada
    subgraph Infra["Helm com AutoScaling de Pods (Sobrecarga de Requests)"]
        Pods["Pods (AutoScaling)"]
    end

    Interface[/"Interface<br/>(Login para entrar na fila)"/]
    Kafka(("EventStreaming<br/>Kafka"))

    %% Controlo de Disponibilidade
    Cron["CRONJOB<br/>30 seg"]
    Contagem["Contagem no número de ingressos"]
    Decisao{"> 10% do<br/>total"}
    Bloqueio(("Bloqueia para<br/>novos eventos<br/>consumer.pause()"))

    %% Fluxo de Compra
    Compra["Fluxo de compra"]
    AtualizaTickets["=- ingressos<br/>comprados"]

    %% Conexões Principais
    Pods --- Interface
    Interface -->|"ClientWaiting"| Kafka

    %% Loop de Verificação
    Kafka --> Cron
    Cron <--> Contagem
    Contagem --> Decisao
    Decisao -->|"Sim, aceita eventos"| Kafka
    Decisao -->|"Não"| Bloqueio

    %% Consumo da Fila e Atualização
    Kafka -->|"Prox da fila"| Compra
    Compra --> AtualizaTickets
    AtualizaTickets -->|"Subtrair da classe"| Contagem

    %% Estilização com contraste garantido para temas claro e escuro
    classDef azul fill:#bdd7ee,stroke:#1f4e78,stroke-width:1.5px,color:#000
    classDef amarelo fill:#fff2cc,stroke:#bf8f00,stroke-width:1.5px,color:#000
    classDef verde fill:#c6efce,stroke:#385723,stroke-width:1.5px,color:#000

    class Interface,Compra,AtualizaTickets azul
    class Kafka,Contagem,Bloqueio amarelo
    class Decisao verde
```
