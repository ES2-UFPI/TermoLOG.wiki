# Contrato de API

## **1. Comunicação nó - backend**
### POST `/{id}/dados` · Gateway
Registra as leituras que o gateway recebeu dos seus nós.
- **Req:** `batch : [{ "sensor_id", "temperatura", "umidade", "data_hora" }]`
- **201:** `{ "aceitas": 12, "rejeitadas": [{ "indice": 3, "sensor_id": "abc", "motivo": "sensor não cadastrado" }] }`
- **401:** `{ "detail": "credencial inválida" }`. Token ausente, inválido ou revogado.
- **403:** `{ "detail": "credencial não pertence a este gateway" }`. O token é válido, mas o `{id}` da URL é de outro gateway.