# Tutorial: ESP32 & DHT22

## Placa Esp32 Pino Soldado Wifi Bluetooth Com Esp32-wroom-32

O módulo ESP32 é um módulo de alta performance para aplicações envolvendo wifi, contando com um baixíssimo consumo de energia. É uma evolução do já conhecido ESP8266, com maior poder de processamento e bluetooth BLE 4.2 embutido.
Na placa temos o chip ESP32 com antena embutida, uma interface usb-serial e regulador de tensão 3.3V. A programação pode ser feita em LUA ou usando a IDE do Arduino através de um cabo micro-usb. Com 4 MB de memória flash, o ESP32 permite criar variadas aplicações para projetos de IoT, acesso remoto, webservers e dataloggers, entre outros.

folha de dados da placa: https://documentation.espressif.com/esp32-wroom-32_datasheet_en.html

## Sensor DHT22

O modulo DHT22 é um sensor de temperatura e umidade que permite fazer leituras de temperaturas entre -40 a +80 graus Celsius e umidade entre 0 a 100%.

## Fluxo
```mermaid
flowchart TD
    A([Ciclo de 600 s: ESP32 acorda]) --> B[GPIO25 = HIGH<br/>LED de status aceso]
    B --> C[Inicializa DHT22<br/>DATA no GPIO4, pull-up 10 kΩ a 3V3]
    C --> D[ESP32 puxa a linha DATA para LOW<br/>sinal de início 1 fio]
    D --> E[DHT22 responde com 40 bits<br/>umidade, temperatura e checksum]
    E --> F{Checksum válido<br/>e leitura ≠ NaN?}
    F -- Não --> G{Tentativas<br/>restantes?}
    G -- Sim, aguarda 2,1 s --> D
    G -- Não --> H[Registra falha de leitura]
    F -- Sim --> I[Temperatura °C e umidade %UR]
    I --> J[Opcional: lê VBAT no ADC1<br/>GPIO34, 0–2,1 V]
    J --> K{Desvio detectado?<br/>RF-03}
    K -- Sim --> L[Aciona buzzer<br/>pino a definir]
    K -- Não --> M[Monta payload]
    L --> M
    H --> M
    M --> N[ESP32 envia o dado]
    N --> O[GPIO25 = LOW<br/>LED apagado]
    O --> P([Dorme até o próximo ciclo de 600 s])
    P --> A

    subgraph Sensor DHT22 / AM2302
      D
      E
    end
    subgraph ESP32 D1 R32
      B
      C
      F
      G
      I
      J
      K
      M
      N
    end
```