## Diagrama de Implantação

Abaixo, o Diagrama de Implantação do TermoLOG:

![Diagrama de Implantação do TermoLOG](./Diagrama%20de%20implantaca%20TermoLOG.png)

O cliente se comunicará com o servidor através de uma interface Web. As ESP'S coletoras de cada unidade
se comunicarão com a ESP central da unidade utilizando
Bluetooth Low Energy. Cada ESP central fica responsável
<img width="1081" height="551" alt="Diagrama de implantaca TermoLOG" src="https://github.com/user-attachments/assets/9e820cc0-f336-4b80-97e3-77b805ce1f2c" />

por organizar e enviar os dados recebidos ao servidor usando HTTPS e uma conexão
VPN. Esses dados serão persistidos no banco PostgreSQL e visualizados na interface mencionada.

Esse nível de acoplamento permite que falhas em uma das
ESP's centrais não afete a coleção de dados das demais. A VPN permite que somente os nós conectados à rede tenham acesso às rotas da API.![alt](url)
