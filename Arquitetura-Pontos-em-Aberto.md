
## Pontos em aberto

1. Topologia do nó central dedicado: dispositivo dedicado (ex. Raspberry Pi) ou um dos próprios ESP32 atuando como concentrador.
2. ~~Estratégia de autenticação na ingestão de dados via HTTPS.~~ Resolvido: cada nó central tem uma chave de API própria ([Contrato de API, 1.1](Arquitetura-Contrato-de-API#11-autenticação)).
3. Escala esperada de nós de borda por nó central, para dimensionar o alcance e a topologia LoRa.
