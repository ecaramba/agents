# Flow: Processo de Checkout e Pagamento

**Sistema:** E-commerce / Módulo de Vendas  
**Data:** 2024-01-20  
**Autor:** Maria Santos  
**Versão:** 1.0

---

## Descrição

Fluxo completo do processo de checkout, desde o usuário clicar em "Finalizar Compra" até a confirmação do pedido e envio do email. Este é o fluxo crítico do nosso sistema de vendas.

**Exemplo de uso:**  
Cliente adiciona produtos ao carrinho, clica em "Finalizar Compra", preenche dados de entrega, escolhe forma de pagamento (cartão de crédito) e confirma. Sistema valida estoque, processa pagamento, cria pedido e envia confirmação por email.

---

## Atores

- **Usuário:** Cliente logado fazendo a compra
- **Sistema:** Backend da aplicação (Node.js)
- **Serviços externos:** 
  - PagarMe (gateway de pagamento)
  - Correios API (cálculo de frete)
  - SendGrid (envio de emails)

---

## Pré-condições

O que precisa estar pronto antes desse fluxo começar:
- [x] Usuário autenticado
- [x] Carrinho tem pelo menos 1 produto
- [x] Produtos têm estoque disponível
- [x] Método de pagamento cadastrado (ou será informado)
- [x] Endereço de entrega cadastrado (ou será informado)

---

## Fluxo Principal (Happy Path)

```mermaid
flowchart TD
    Start([Cliente clica Finalizar Compra]) --> A[Valida carrinho]
    A --> B[Calcula frete]
    B --> C[Exibe resumo]
    C --> D{Cliente confirma?}
    D -->|Não| Cancel([Volta ao carrinho])
    D -->|Sim| E[Valida estoque novamente]
    E --> F[Reserva estoque]
    F --> G[Processa pagamento]
    G --> H{Pagamento OK?}
    H -->|Não| Error[Mostra erro e libera estoque]
    Error --> Cancel
    H -->|Sim| I[Cria pedido]
    I --> J[Envia email confirmação]
    J --> K[Limpa carrinho]
    K --> End([Mostra tela de sucesso])
```

### Passo a passo detalhado

**1. Valida carrinho**
- **O que acontece:** Sistema verifica se carrinho ainda é válido
- **Quem faz:** Backend
- **Sistema/arquivo envolvido:** `src/services/CartService.js:validateCart()`
- **Validações:** 
  - Produtos ainda existem no catálogo
  - Preços não mudaram (se mudaram, atualiza)
  - Quantidade solicitada <= estoque disponível

**2. Calcula frete**
- **O que acontece:** Chama API dos Correios para calcular frete
- **Quem faz:** Backend
- **Sistema/arquivo envolvido:** `src/services/ShippingService.js:calculateShipping()`
- **Validações:** 
  - CEP válido
  - Peso total <= limite permitido
  - Timeout de 10s na API

**3. Exibe resumo**
- **O que acontece:** Mostra resumo com produtos, frete, total
- **Quem faz:** Frontend
- **Sistema/arquivo envolvido:** `frontend/pages/Checkout/Summary.jsx`
- **Validações:** N/A (apenas exibição)

**4. Cliente confirma**
- **O que acontece:** Usuário revisa e clica "Confirmar Pedido"
- **Quem faz:** Usuário
- **Sistema/arquivo envolvido:** Frontend
- **Validações:** N/A

**5. Valida estoque novamente**
- **O que acontece:** Revalida estoque (pode ter mudado desde o passo 1)
- **Quem faz:** Backend
- **Sistema/arquivo envolvido:** `src/services/InventoryService.js:checkStock()`
- **Validações:** Estoque disponível >= quantidade solicitada

**6. Reserva estoque**
- **O que acontece:** Marca produtos como "reservados" por 15 minutos
- **Quem faz:** Backend
- **Sistema/arquivo envolvido:** `src/services/InventoryService.js:reserveStock()`
- **Validações:** Transação atômica no banco

**7. Processa pagamento**
- **O que acontece:** Envia dados para PagarMe e processa cobrança
- **Quem faz:** Backend
- **Sistema/arquivo envolvido:** `src/services/PaymentService.js:processPayment()`
- **Validações:** 
  - Dados de cartão válidos
  - Valor corresponde ao total do pedido
  - Timeout de 30s

**8. Pagamento aprovado?**
- **O que acontece:** Verifica resposta do gateway
- **Quem faz:** Backend
- **Sistema/arquivo envolvido:** `src/services/PaymentService.js`
- **Validações:** Status === "approved"

**9. Cria pedido**
- **O que acontece:** Insere pedido no banco com status "confirmado"
- **Quem faz:** Backend
- **Sistema/arquivo envolvido:** `src/services/OrderService.js:createOrder()`
- **Validações:** Transação que cria order + order_items + atualiza estoque

**10. Envia email confirmação**
- **O que acontece:** Envia email assíncrono via SendGrid
- **Quem faz:** Background job
- **Sistema/arquivo envolvido:** `src/jobs/OrderConfirmationJob.js`
- **Validações:** Template existe, dados completos

**11. Limpa carrinho**
- **O que acontece:** Remove itens do carrinho do usuário
- **Quem faz:** Backend
- **Sistema/arquivo envolvido:** `src/services/CartService.js:clearCart()`
- **Validações:** N/A

**12. Mostra tela de sucesso**
- **O que acontece:** Redireciona para página de confirmação
- **Quem faz:** Frontend
- **Sistema/arquivo envolvido:** `frontend/pages/OrderSuccess.jsx`
- **Validações:** N/A

---

## Fluxos Alternativos

### Fluxo Alternativo 1: Produto sem estoque durante validação

**Quando acontece:** No passo 5, um ou mais produtos não têm estoque suficiente

```mermaid
flowchart TD
    Start([Valida estoque novamente]) --> Check{Tem estoque?}
    Check -->|Não| A[Remove produtos sem estoque]
    A --> B[Recalcula total]
    B --> C[Notifica usuário]
    C --> D([Volta ao carrinho])
```

**Passos:**
1. Sistema identifica produtos sem estoque
2. Remove produtos do carrinho
3. Recalcula total
4. Mostra mensagem: "Desculpe, [produto X] não está mais disponível"
5. Usuário precisa revisar carrinho

**Retorna ao fluxo principal em:** Passo 1 (usuário revisa e tenta finalizar novamente)

---

### Fluxo Alternativo 2: Pagamento parcial aprovado (split de cartões)

**Quando acontece:** Usuário quer pagar com 2 cartões

```mermaid
flowchart TD
    Start([Processa pagamento]) --> A[Processa cartão 1]
    A --> B{Cartão 1 OK?}
    B -->|Não| Error([Erro total])
    B -->|Sim| C[Processa cartão 2]
    C --> D{Cartão 2 OK?}
    D -->|Não| E[Estorna cartão 1]
    E --> Error
    D -->|Sim| Success([Ambos aprovados])
```

**Passos:**
1. Processa primeiro cartão com valor X
2. Se aprovado, processa segundo cartão com valor Y
3. Se segundo falhar, estorna primeiro automaticamente
4. Se ambos aprovarem, continua fluxo normal

**Retorna ao fluxo principal em:** Passo 9 (cria pedido)

---

## Fluxos de Exceção (Errors)

### Erro 1: Gateway de pagamento offline

**Quando acontece:** Timeout ou erro 5xx do PagarMe no passo 7

```mermaid
flowchart TD
    Error([Gateway offline]) --> Check{Tentativa < 3?}
    Check -->|Sim| Retry[Aguarda 2s e tenta novamente]
    Retry --> Check
    Check -->|Não| Log[Loga erro]
    Log --> Release[Libera estoque reservado]
    Release --> Notify[Notifica usuário]
    Notify --> End([Mostra erro genérico])
```

**Tratamento:**
1. Sistema tenta 3 vezes com intervalo de 2s
2. Se todas falharem, libera estoque reservado
3. Loga erro com detalhes (ErrorService)
4. Mostra ao usuário: "Erro ao processar pagamento. Tente novamente em alguns minutos."

**Código de erro:** `PAYMENT_GATEWAY_UNAVAILABLE`  
**Mensagem:** "Desculpe, estamos com problemas temporários. Seu pedido não foi cobrado. Tente novamente em alguns minutos."

---

### Erro 2: Estoque acabou entre validação e reserva

**Quando acontece:** Race condition - estoque acaba entre passo 5 e 6

```mermaid
flowchart TD
    Error([Falha ao reservar]) --> Log[Loga race condition]
    Log --> Update[Atualiza carrinho]
    Update --> Notify[Notifica usuário]
    Notify --> End([Volta ao carrinho])
```

**Tratamento:**
1. Sistema detecta falha na reserva (constraint no banco)
2. Loga ocorrência (importante para métricas)
3. Atualiza carrinho removendo produto sem estoque
4. Mostra ao usuário: "Ops! [Produto X] acabou de esgotar. Removemos do seu carrinho."

**Código de erro:** `STOCK_DEPLETED`  
**Mensagem:** "Produto '[Nome]' não está mais disponível e foi removido do carrinho."

---

### Erro 3: Pagamento recusado

**Quando acontece:** Gateway retorna status "refused" no passo 8

```mermaid
flowchart TD
    Error([Pagamento recusado]) --> Release[Libera estoque reservado]
    Release --> Log[Loga motivo da recusa]
    Log --> Check{Motivo específico?}
    Check -->|Saldo insuficiente| A[Mensagem: sem saldo]
    Check -->|Cartão inválido| B[Mensagem: cartão inválido]
    Check -->|Outro| C[Mensagem: genérica]
    A --> End([Mantém no checkout])
    B --> End
    C --> End
```

**Tratamento:**
1. Libera estoque reservado
2. Loga motivo detalhado da recusa
3. Mostra mensagem específica baseada no motivo
4. Mantém usuário na tela de checkout para tentar outro método

**Código de erro:** `PAYMENT_REFUSED`  
**Mensagens:**
- Saldo insuficiente: "Pagamento recusado: saldo insuficiente"
- Cartão inválido: "Cartão inválido ou dados incorretos"
- Genérico: "Pagamento não autorizado. Tente outro método."

---

## Diagrama de Sequência

```mermaid
sequenceDiagram
    participant U as Usuário
    participant F as Frontend
    participant B as Backend
    participant DB as Database
    participant Pay as PagarMe API
    participant Ship as Correios API
    participant Email as SendGrid

    U->>F: 1. Clica "Finalizar Compra"
    F->>B: 2. POST /api/checkout/validate
    B->>DB: 3. Consulta carrinho
    DB-->>B: 4. Dados do carrinho
    B->>DB: 5. Verifica estoque
    DB-->>B: 6. Estoque OK
    B->>Ship: 7. Calcula frete
    Ship-->>B: 8. Frete calculado
    B-->>F: 9. Response {total, frete}
    F-->>U: 10. Exibe resumo
    
    U->>F: 11. Confirma pedido
    F->>B: 12. POST /api/checkout/confirm
    B->>DB: 13. Revalida estoque
    DB-->>B: 14. Estoque OK
    B->>DB: 15. Reserva estoque (15min)
    DB-->>B: 16. Reservado
    
    B->>Pay: 17. POST /charge
    Pay-->>B: 18. Pagamento aprovado
    
    B->>DB: 19. BEGIN TRANSACTION
    B->>DB: 20. INSERT order
    B->>DB: 21. INSERT order_items
    B->>DB: 22. UPDATE stock
    B->>DB: 23. COMMIT
    DB-->>B: 24. Order #12345 criado
    
    B-)Email: 25. Queue email job (async)
    
    B->>DB: 26. DELETE cart_items
    B-->>F: 27. 200 OK {orderId: 12345}
    F-->>U: 28. Redireciona para Success page
    
    Note over Email: Email enviado em background
    Email->>Email: Processa fila
    Email->>U: Envia email confirmação
```

---

## Dados Trafegados

### Request: POST /api/checkout/confirm
```json
{
  "cartId": "abc123",
  "shippingAddress": {
    "street": "Rua X",
    "number": "123",
    "city": "São Paulo",
    "state": "SP",
    "zipCode": "01234-567"
  },
  "payment": {
    "method": "credit_card",
    "cardNumber": "4111111111111111",
    "cardName": "JOAO SILVA",
    "expiryMonth": "12",
    "expiryYear": "2025",
    "cvv": "123",
    "installments": 1
  }
}
```

### Response (Sucesso)
```json
{
  "status": "success",
  "data": {
    "orderId": "ORD-12345",
    "total": 150.90,
    "paymentStatus": "approved",
    "transactionId": "txn_abc123xyz",
    "estimatedDelivery": "2024-02-05"
  }
}
```

### Response (Erro - Pagamento Recusado)
```json
{
  "status": "error",
  "code": "PAYMENT_REFUSED",
  "message": "Pagamento recusado: saldo insuficiente",
  "details": {
    "reason": "insufficient_funds",
    "retryable": true
  }
}
```

### Response (Erro - Produto sem estoque)
```json
{
  "status": "error",
  "code": "STOCK_DEPLETED",
  "message": "Alguns produtos não estão mais disponíveis",
  "details": {
    "unavailableProducts": [
      {
        "productId": "prod-789",
        "name": "Camiseta Azul M",
        "requestedQty": 2,
        "availableQty": 0
      }
    ]
  }
}
```

---

## Arquivos e Componentes Envolvidos

| Arquivo | Responsabilidade | Tecnologia |
|---------|------------------|------------|
| `src/controllers/CheckoutController.js` | Orquestra fluxo de checkout | Node.js/Express |
| `src/services/CartService.js` | Gerencia carrinho | Node.js |
| `src/services/InventoryService.js` | Controla estoque | Node.js + MySQL |
| `src/services/ShippingService.js` | Cálculo de frete | Node.js + API Correios |
| `src/services/PaymentService.js` | Integração pagamento | Node.js + PagarMe SDK |
| `src/services/OrderService.js` | Criação de pedidos | Node.js + MySQL |
| `src/jobs/OrderConfirmationJob.js` | Email assíncrono | BullMQ + SendGrid |
| `src/middleware/auth.js` | Valida autenticação | JWT |
| `frontend/pages/Checkout/Summary.jsx` | UI do resumo | React |
| `frontend/pages/OrderSuccess.jsx` | Tela de sucesso | React |

---

## Integrações Externas

### PagarMe (Gateway de Pagamento)
- **Endpoint:** `https://api.pagar.me/1/transactions`
- **Método:** POST
- **Autenticação:** API Key (Header: `Authorization: Bearer xxx`)
- **Timeout:** 30s
- **Retry:** 3 tentativas com backoff exponencial (2s, 4s, 8s)
- **O que faz:** Processa cobrança no cartão de crédito
- **Docs:** https://docs.pagar.me/

### Correios API
- **Endpoint:** `https://api.correios.com.br/calcPreco`
- **Método:** GET
- **Autenticação:** CNPJ + Token
- **Timeout:** 10s
- **Retry:** 2 tentativas (5s delay)
- **O que faz:** Calcula frete e prazo de entrega
- **Fallback:** Se API falhar, usa tabela de frete pré-definida

### SendGrid
- **Endpoint:** `https://api.sendgrid.com/v3/mail/send`
- **Método:** POST
- **Autenticação:** API Key (Header)
- **Timeout:** 15s
- **Retry:** Sim (gerenciado pela fila)
- **O que faz:** Envia email de confirmação do pedido
- **Template:** `order-confirmation` (ID: d-xxx)

---

## Regras de Negócio

1. **Reserva de Estoque Temporária**
   - **Descrição:** Quando usuário confirma, estoque fica reservado por 15 minutos
   - **Onde está implementada:** `src/services/InventoryService.js:reserveStock()` (linha 78)
   - **Exemplo:** Usuário confirma pedido → estoque decrementado na coluna `reserved_quantity` → se pagamento não completar em 15min, estoque é liberado automaticamente (cronjob)

2. **Preço Congelado no Carrinho**
   - **Descrição:** Preço do produto no carrinho NÃO muda automaticamente se preço mudar no catálogo
   - **Onde está implementada:** `src/services/CartService.js:addToCart()` (linha 45)
   - **Exemplo:** Produto custa R$100 → usuário adiciona ao carrinho → preço sobe para R$120 → usuário paga R$100 (preço congelado no carrinho)
   - **Exceção:** Admin pode forçar atualização de preços via script

3. **Frete Grátis acima de R$200**
   - **Descrição:** Pedidos com subtotal >= R$200 têm frete grátis
   - **Onde está implementada:** `src/services/ShippingService.js:calculateShipping()` (linha 23)
   - **Exemplo:** Carrinho = R$199,99 → frete = R$15 | Carrinho = R$200,01 → frete = R$0

4. **Limite de 10 unidades por produto**
   - **Descrição:** Cliente não pode comprar mais de 10 unidades do mesmo produto em um único pedido
   - **Onde está implementada:** `src/services/CartService.js:validateQuantity()` (linha 112)
   - **Exemplo:** Usuário tenta adicionar 15 unidades → sistema permite apenas 10

5. **Parcelamento até 12x sem juros acima de R$300**
   - **Descrição:** Valor mínimo R$300 para parcelar, máximo 12x, sem juros
   - **Onde está implementada:** `src/services/PaymentService.js:calculateInstallments()` (linha 67)
   - **Exemplo:** Pedido R$299 → só à vista | Pedido R$300 → até 12x de R$25

---

## Performance

**Tempo médio de execução:** 4,5 segundos (do clique "confirmar" até a resposta)  
**SLA:** 10 segundos (timeout)  
**Volume esperado:** ~500 checkouts/dia (~0,3 req/s em pico)

**Breakdown de tempo:**
- Validação e reserva: 200ms
- Cálculo de frete: 1,5s (API Correios)
- Processamento pagamento: 2,5s (PagarMe)
- Criação do pedido: 300ms

**Gargalos conhecidos:**
1. **API dos Correios é lenta**
   - **Mitigação:** Cache de frete por CEP + peso por 1 hora, fallback para tabela pré-calculada se timeout
   
2. **Gateway pode ficar lento em picos**
   - **Mitigação:** Timeout configurado, mensagem clara ao usuário, permitir retry

3. **Lock de estoque pode causar contenção**
   - **Mitigação:** Usar SELECT FOR UPDATE com timeout curto, considerar otimistic locking no futuro

---

## Logs e Monitoramento

### Eventos logados

```javascript
// Início do checkout
{
  "level": "INFO",
  "event": "CHECKOUT_STARTED",
  "userId": "user-123",
  "cartId": "cart-abc",
  "itemCount": 3,
  "total": 150.90
}

// Estoque reservado
{
  "level": "INFO",
  "event": "STOCK_RESERVED",
  "orderId": "ORD-12345",
  "products": ["prod-1", "prod-2"]
}

// Pagamento processado
{
  "level": "INFO",
  "event": "PAYMENT_PROCESSED",
  "orderId": "ORD-12345",
  "amount": 150.90,
  "status": "approved",
  "transactionId": "txn-xyz",
  "duration": 2453
}

// Pedido criado
{
  "level": "INFO",
  "event": "ORDER_CREATED",
  "orderId": "ORD-12345",
  "userId": "user-123",
  "total": 150.90
}

// Erro de pagamento
{
  "level": "ERROR",
  "event": "PAYMENT_FAILED",
  "orderId": "ORD-12345",
  "errorCode": "PAYMENT_REFUSED",
  "reason": "insufficient_funds",
  "transactionId": "txn-xyz"
}
```

### Métricas monitoradas (New Relic)

- `checkout.started` (counter)
- `checkout.completed` (counter)
- `checkout.failed` (counter)
- `checkout.duration` (histogram)
- `payment.success_rate` (gauge)
- `stock.depleted_during_checkout` (counter)

### Alertas configurados

| Alerta | Condição | Ação |
|--------|----------|------|
| Taxa de sucesso < 95% | Em janela de 5min | Slack #tech-alerts |
| Tempo médio > 8s | Em janela de 10min | Slack #tech-alerts |
| Gateway com erro | 5 erros em 1min | Slack #tech-critical + SMS |
| Estoque esgotando em checkout | > 10 ocorrências/hora | Slack #operations |

---

## Pós-condições

O que deve ser verdade depois que esse fluxo termina com sucesso:

- [x] Pedido criado no banco (`orders` table)
- [x] Itens do pedido registrados (`order_items` table)
- [x] Estoque atualizado (decrementado)
- [x] Carrinho limpo
- [x] Transação de pagamento registrada (`transactions` table)
- [x] Email de confirmação na fila
- [x] Usuário redirecionado para página de sucesso

---

## Casos de Teste

### Teste 1: Happy Path Completo

**Input:**
- Usuário autenticado: `user-123`
- Carrinho válido com 2 produtos
- Estoque disponível
- Cartão válido
- CEP válido

**Ações:**
1. POST /api/checkout/validate
2. Verifica resposta OK
3. POST /api/checkout/confirm com dados de pagamento
4. Aguarda resposta

**Output esperado:**
```json
{
  "status": "success",
  "data": {
    "orderId": "ORD-XXXXX",
    "paymentStatus": "approved"
  }
}
```

**Verificações no banco:**
- Pedido existe
- Estoque decrementado
- Carrinho vazio

---

### Teste 2: Produto sem estoque

**Input:**
- Carrinho com produto que tem `stock = 0`

**Ações:**
1. POST /api/checkout/validate

**Output esperado:**
```json
{
  "status": "error",
  "code": "STOCK_DEPLETED",
  "details": {
    "unavailableProducts": [...]
  }
}
```

---

### Teste 3: Pagamento recusado

**Input:**
- Cartão de teste que simula recusa: `4000000000000002`

**Ações:**
1. POST /api/checkout/confirm

**Output esperado:**
```json
{
  "status": "error",
  "code": "PAYMENT_REFUSED"
}
```

**Verificações:**
- Estoque NÃO foi decrementado
- Pedido NÃO foi criado
- Transação logada como "refused"

---

### Teste 4: Gateway offline

**Input:**
- Mock da API PagarMe retornando timeout

**Ações:**
1. POST /api/checkout/confirm
2. Sistema tenta 3x
3. Todas falham

**Output esperado:**
```json
{
  "status": "error",
  "code": "PAYMENT_GATEWAY_UNAVAILABLE"
}
```

**Verificações:**
- Estoque reservado foi liberado
- Erro logado
- Usuário recebe mensagem amigável

---

## Segurança

### Autenticação e Autorização
- **Quem pode acessar:** Apenas usuários autenticados (JWT token válido)
- **Como valida permissões:** Middleware `auth.js` verifica token em todas as rotas `/api/checkout/*`
- **Rate limiting:** Máximo 10 tentativas de checkout por usuário em 10 minutos

### Dados Sensíveis
- **Dados sensíveis:** Número de cartão, CVV, senha
- **Proteção:**
  - Cartão nunca armazenado no banco (tokenizado pelo PagarMe)
  - CVV nunca logado
  - Comunicação via HTTPS/TLS 1.3
  - Logs sanitizados (cartão mascarado: `****1111`)

### Vulnerabilidades Conhecidas
1. **Race condition no estoque**
   - **Descrição:** Dois usuários podem comprar último item simultaneamente
   - **Mitigação:** SELECT FOR UPDATE na reserva, constraint de integridade no banco
   
2. **Replay attack em requisição de pagamento**
   - **Descrição:** Atacante pode tentar reenviar mesma requisição
   - **Mitigação:** Idempotency key gerada no frontend, verificada no backend

---

## Dependências

- [x] PagarMe API deve estar acessível (fallback: mostrar erro)
- [x] Correios API acessível (fallback: tabela pré-calculada)
- [x] SendGrid acessível (fallback: fila com retry infinito)
- [x] MySQL disponível (SLA: 99.9%)
- [x] Redis para cache de frete (opcional, não crítico)

---

## Notas e Observações

### Notas importantes
- Este é o fluxo **crítico** do negócio - qualquer mudança requer testes extensivos
- Gateway PagarMe tem limite de 100 req/s - estamos longe disso, mas monitorar
- Cronjob libera estoques reservados a cada 5 minutos (`src/cron/releaseExpiredReservations.js`)

### Limitações conhecidas
- Não suporta boleto bancário ainda (planejado para Q2/2024)
- Não suporta cupom de desconto (planejado para Q1/2024)
- Frete internacional não implementado

### Workarounds temporários
- API Correios às vezes retorna timeout - nesse caso usamos tabela estática de frete que está em `src/config/fallbackShipping.json`

---

## Histórico de Mudanças

| Data | Versão | Autor | Mudança |
|------|--------|-------|---------|
| 2024-01-20 | 1.0 | Maria Santos | Criação do documento |
| 2024-01-22 | 1.1 | João Silva | Adicionado fluxo alternativo de split de cartões |

---

## Referências

- [ADR-003: Escolha do Gateway de Pagamento](ADR-003-pagarme.md)
- [Design Doc: Sistema de Estoque](design-inventory-system.md)
- [Documentação PagarMe](https://docs.pagar.me)
- [Issue #456: Melhorar fluxo de checkout](https://github.com/empresa/projeto/issues/456)
- [Runbook: Incident Response para checkout fora](https://wiki.empresa.com/runbooks/checkout-down)
