## Diagrama de Implantação

Abaixo, o Diagrama de Implantação do TermoLOG:

<img width="1082" height="552" alt="Diagrama_atualizado drawio" src="https://github.com/user-attachments/assets/fe3eb05b-b401-4b04-bc75-8da731b5ba02" />

O cliente se comunicará com o servidor através de uma interface Web. As ESPs coletoras de cada unidade se comunicarão com a ESP central da unidade utilizando LoRa. Cada ESP central fica responsável por organizar e enviar os dados recebidos ao servidor usando HTTPS e uma conexão VPN. Esses dados serão persistidos no banco PostgreSQL e visualizados na interface mencionada.

Esse nível de acoplamento permite que falhas em uma das ESPs centrais não afetem a coleta de dados das demais. A VPN permite que somente os nós conectados à rede tenham acesso às rotas da API.
