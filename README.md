# Bank Suitability API Gateway 🚪🏦

AWS **API Gateway (REST API)** na frente da
[bank-suitability-api](https://github.com/DiegoLins10/bank-suitability-api),
definido **via OpenAPI 3** (`openapi.yaml`) e publicado com **AWS SAM**
(`template.yaml`).

## Rotas expostas

| Método | Rota | Backend |
|---|---|---|
| POST | `/api/suitability/evaluate` | `POST {BackendBaseUrl}/api/suitability/evaluate` |
| POST | `/api/suitability/validate-product` | `POST {BackendBaseUrl}/api/suitability/validate-product` |
| GET | `/health` | `GET {BackendBaseUrl}/health` |

Integração `http_proxy`: o Gateway repassa método, headers (incl. `Authorization`)
e body sem transformação, então o JWT Bearer da API continua valendo.

## Deploy

Pré-requisitos: AWS CLI + SAM CLI configurados.

1. No `openapi.yaml`, troque `${BackendBaseUrl}` pela URL pública real da
   `bank-suitability-api` (ex.: `https://api.exemplo.com`).
2. Publique:

```bash
sam deploy --guided --stack-name bank-suitability-api-gateway --region sa-east-1
```

3. Teste:

```bash
curl -X POST "$API_URL/api/suitability/evaluate" \
  -H 'Content-Type: application/json' \
  -H 'Authorization: Bearer <token>' \
  -d '{"idade":24,"rendaMensal":10000,"objetivo":"crescimento","prazo":"longo","experiencia":"media","toleranciaRisco":8,"possuiReservaEmergencia":true}'
```

## Alternativa: importar direto no console/CLI

```bash
aws apigateway import-rest-api \
  --parameters endpointConfigurationTypes=REGIONAL \
  --body fileb://openapi.yaml
```

> Nesse caminho, troque `${BackendBaseUrl}` antes de importar e crie o
> stage/deployment em seguida.

## Observações

- Throttling configurado no SAM: 100 req/s, burst 200.
- CORS liberado para `GET,POST,OPTIONS` — restrinja `AllowOrigin` em produção.
- Próximos passos sugeridos: authorizer JWT no próprio Gateway, API key +
  usage plan, WAF e domínio customizado.
