# ms-sgl-api-gateway-v1
API Gateway do Sistema Gerenciador de Lava-Jato:
- Ponto unico de entrada.
- Responsavel por Rate Limiting, CORS e roteamento.
- Valida o JWT e injeta o X-Tenant-ID no header das requisições internas.
