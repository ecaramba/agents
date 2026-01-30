# Guia de Diagramas Mermaid

## Índice

1. [O que é Mermaid?](#o-que-é-mermaid)
2. [Flowchart (Fluxograma)](#flowchart)
3. [Sequence Diagram (Diagrama de Sequência)](#sequence-diagram)
4. [Class Diagram (Diagrama de Classes)](#class-diagram)
5. [State Diagram (Diagrama de Estados)](#state-diagram)
6. [Entity Relationship (ER Diagram)](#entity-relationship)
7. [Gantt Chart (Cronograma)](#gantt-chart)
8. [Dicas e Boas Práticas](#dicas-e-boas-práticas)

---

## O que é Mermaid?

Mermaid é uma ferramenta que permite criar diagramas usando **apenas texto**.

### Por que usar?

✅ Versionável no Git  
✅ Fácil de editar  
✅ Não precisa de ferramentas visuais  
✅ Renderiza automaticamente no GitHub, GitLab, etc  

### Como usar?

- Online: [Mermaid](https://mermaid.ai/)
- Online: [Mermaid Free](https://mermaid.live/)
- Plugin do VScode: [VSCode](https://marketplace.visualstudio.com/items?itemName=vstirbu.vscode-mermaid-preview)


## Flowchart

### O que é?

Diagrama de fluxo mostrando processo ou algoritmo passo a passo.

Em arquivos Markdown, coloque o código entre:

````markdown
```mermaid
// seu diagrama aqui
```
````

### Quando usar?

- Documentar lógica de negócio
- Mostrar decisões e caminhos
- Explicar processos

### Sintaxe Básica

```mermaid
flowchart TD
    Start([Início]) --> A[Passo 1]
    A --> B{Decisão?}
    B -->|Sim| C[Passo 2a]
    B -->|Não| D[Passo 2b]
    C --> End([Fim])
    D --> End
```

**Código:**

```
flowchart TD
    Start([Início]) --> A[Passo 1]
    A --> B{Decisão?}
    B -->|Sim| C[Passo 2a]
    B -->|Não| D[Passo 2b]
    C --> End([Fim])
    D --> End
```

### Direções de Fluxo

```
flowchart TD    ← Top to Down (cima para baixo)
flowchart LR    ← Left to Right (esquerda para direita)
flowchart RL    ← Right to Left
flowchart BT    ← Bottom to Top
```

### Tipos de Nós

```mermaid
flowchart LR
    A[Retângulo - Processo]
    B([Retângulo arredondado - Início/Fim])
    C{Losango - Decisão}
    D[(Cilindro - Banco de Dados)]
    E{{Hexágono - Preparação}}
    F[/Paralelogramo - Input/Output/]
```

**Código:**

```
flowchart LR
    A[Retângulo - Processo]
    B([Retângulo arredondado - Início/Fim])
    C{Losango - Decisão}
    D[(Cilindro - Banco de Dados)]
    E{{Hexágono - Preparação}}
    F[/Paralelogramo - Input/Output/]
```

### Tipos de Conexões

```mermaid
flowchart LR
    A --> B
    B -.-> C
    C ==> D
    D -->|texto| E
```

**Código:**

```
flowchart LR
    A --> B          ← Seta normal
    B -.-> C         ← Linha pontilhada
    C ==> D          ← Linha grossa
    D -->|texto| E   ← Seta com rótulo
```

### Exemplo Prático: Login

```mermaid
flowchart TD
    Start([Usuário acessa login]) --> Input[Digita email e senha]
    Input --> Validate{Credenciais válidas?}
    Validate -->|Não| Error[Mostra erro]
    Error --> Input
    Validate -->|Sim| Check2FA{Tem 2FA habilitado?}
    Check2FA -->|Não| Success[Login realizado]
    Check2FA -->|Sim| Send[Envia código SMS]
    Send --> Enter[Usuário digita código]
    Enter --> Verify{Código correto?}
    Verify -->|Não| Error2[Erro: código inválido]
    Error2 --> Enter
    Verify -->|Sim| Success
    Success --> End([Redireciona para dashboard])
```

**Código:**

```
flowchart TD
    Start([Usuário acessa login]) --> Input[Digita email e senha]
    Input --> Validate{Credenciais válidas?}
    Validate -->|Não| Error[Mostra erro]
    Error --> Input
    Validate -->|Sim| Check2FA{Tem 2FA habilitado?}
    Check2FA -->|Não| Success[Login realizado]
    Check2FA -->|Sim| Send[Envia código SMS]
    Send --> Enter[Usuário digita código]
    Enter --> Verify{Código correto?}
    Verify -->|Não| Error2[Erro: código inválido]
    Error2 --> Enter
    Verify -->|Sim| Success
    Success --> End([Redireciona para dashboard])
```

### Exemplo Prático: Processamento de Pedido

```mermaid
flowchart TD
    Start([Novo pedido]) --> ValidCart[Valida carrinho]
    ValidCart --> CheckStock{Tem estoque?}
    CheckStock -->|Não| NoStock[Notifica sem estoque]
    NoStock --> End1([Pedido cancelado])
    CheckStock -->|Sim| CalcShip[Calcula frete]
    CalcShip --> Payment[Processa pagamento]
    Payment --> PayOK{Pagamento aprovado?}
    PayOK -->|Não| PayFail[Notifica falha]
    PayFail --> End2([Pedido recusado])
    PayOK -->|Sim| Reserve[Reserva estoque]
    Reserve --> Notify[Notifica cliente]
    Notify --> Queue[Adiciona fila separação]
    Queue --> End3([Pedido confirmado])
```

---

## Sequence Diagram

### O que é?

Mostra interação entre objetos/sistemas ao longo do tempo.

### Quando usar?

- Documentar APIs
- Mostrar integrações
- Fluxo de requisições
- Comunicação entre componentes

### Sintaxe Básica

```mermaid
sequenceDiagram
    participant U as Usuário
    participant F as Frontend
    participant B as Backend
    participant DB as Database
    
    U->>F: 1. Clica em "Salvar"
    F->>B: 2. POST /api/save
    B->>DB: 3. INSERT INTO users
    DB-->>B: 4. OK
    B-->>F: 5. 200 OK
    F-->>U: 6. Mostra sucesso
```

**Código:**

```
sequenceDiagram
    participant U as Usuário
    participant F as Frontend
    participant B as Backend
    participant DB as Database
    
    U->>F: 1. Clica em "Salvar"
    F->>B: 2. POST /api/save
    B->>DB: 3. INSERT INTO users
    DB-->>B: 4. OK
    B-->>F: 5. 200 OK
    F-->>U: 6. Mostra sucesso
```

### Tipos de Setas

```mermaid
sequenceDiagram
    A->>B: Seta sólida (mensagem síncrona)
    A-->>B: Seta tracejada (resposta)
    A-)B: Seta aberta (assíncrona)
    A-xB: Seta com X (mensagem perdida)
```

**Código:**

```
A->>B: Seta sólida (mensagem síncrona)
A-->>B: Seta tracejada (resposta)
A-)B: Seta aberta (assíncrona)
A-xB: Seta com X (mensagem perdida)
```

### Loops e Condições

```mermaid
sequenceDiagram
    participant C as Cliente
    participant S as Servidor
    
    C->>S: Request
    
    alt Sucesso
        S-->>C: 200 OK
    else Erro
        S-->>C: 500 Error
    end
    
    loop Retry 3x
        C->>S: Tenta novamente
        S-->>C: Resposta
    end
```

**Código:**

```
sequenceDiagram
    participant C as Cliente
    participant S as Servidor
    
    C->>S: Request
    
    alt Sucesso
        S-->>C: 200 OK
    else Erro
        S-->>C: 500 Error
    end
    
    loop Retry 3x
        C->>S: Tenta novamente
        S-->>C: Resposta
    end
```

### Exemplo Prático: Checkout com Pagamento

```mermaid
sequenceDiagram
    participant U as Usuário
    participant F as Frontend
    participant B as Backend
    participant DB as Database
    participant Pay as Gateway Pagamento
    participant Email as Serviço Email
    
    U->>F: Clica "Finalizar Compra"
    F->>B: POST /api/checkout
    
    B->>DB: Valida estoque
    DB-->>B: Estoque OK
    
    B->>Pay: Processa pagamento
    Pay-->>B: Pagamento aprovado
    
    B->>DB: Cria pedido
    B->>DB: Atualiza estoque
    DB-->>B: Pedido #12345
    
    B-)Email: Envia confirmação (async)
    
    B-->>F: 200 OK {orderId: 12345}
    F-->>U: Mostra "Pedido confirmado!"
    
    Note over Email: Email enviado em background
```

### Exemplo Prático: Login com OAuth

```mermaid
sequenceDiagram
    participant U as Usuário
    participant A as App
    participant O as OAuth Provider
    participant API as Backend API
    
    U->>A: Clica "Login com Google"
    A->>O: Redireciona para OAuth
    O->>U: Pede permissões
    U->>O: Aprova
    O-->>A: Retorna código
    A->>API: POST /auth/callback {code}
    API->>O: Valida código
    O-->>API: Token válido + dados
    API->>API: Cria/atualiza usuário
    API-->>A: JWT token
    A->>A: Salva token
    A-->>U: Login completo
```

---

## Class Diagram

### O que é?

Mostra estrutura de classes e relacionamentos.

### Quando usar?

- Documentar modelos de dados
- Mostrar herança e composição
- Design orientado a objetos

### Sintaxe Básica

```mermaid
classDiagram
    class User {
        +String name
        +String email
        +login()
        +logout()
    }
    
    class Admin {
        +String permissions
        +deleteUser()
    }
    
    User <|-- Admin
```

**Código:**

```
classDiagram
    class User {
        +String name
        +String email
        +login()
        +logout()
    }
    
    class Admin {
        +String permissions
        +deleteUser()
    }
    
    User <|-- Admin    ← Admin herda de User
```

### Relacionamentos

```mermaid
classDiagram
    A <|-- B : Herança
    C *-- D : Composição
    E o-- F : Agregação
    G <-- H : Associação
    I -- J : Link
    K ..> L : Dependência
    M ..|> N : Realização
```

**Símbolos:**

- `<|--` : Herança
- `*--` : Composição (parte de)
- `o--` : Agregação (tem um)
- `<--` : Associação
- `..>` : Dependência
- `..|>` : Implementa interface

### Exemplo Prático: Sistema de E-commerce

```mermaid
classDiagram
    class User {
        +int id
        +String name
        +String email
        +String password
        +register()
        +login()
    }
    
    class Customer {
        +String shippingAddress
        +String phone
        +placeOrder()
        +viewOrders()
    }
    
    class Admin {
        +Array permissions
        +manageProducts()
        +viewReports()
    }
    
    class Order {
        +int id
        +DateTime createdAt
        +float total
        +String status
        +calculateTotal()
        +cancel()
    }
    
    class OrderItem {
        +int quantity
        +float price
        +getSubtotal()
    }
    
    class Product {
        +int id
        +String name
        +float price
        +int stock
        +updateStock()
    }
    
    User <|-- Customer
    User <|-- Admin
    Customer "1" --> "*" Order : places
    Order "1" *-- "*" OrderItem : contains
    OrderItem "*" --> "1" Product : references
```

---

## State Diagram

### O que é?

Mostra estados possíveis de um objeto e transições.

### Quando usar?

- Documentar ciclo de vida
- Workflows com estados
- Máquinas de estado

### Sintaxe Básica

```mermaid
stateDiagram-v2
    [*] --> Criado
    Criado --> EmProcessamento : iniciar
    EmProcessamento --> Concluído : finalizar
    EmProcessamento --> Cancelado : cancelar
    Concluído --> [*]
    Cancelado --> [*]
```

**Código:**

```
stateDiagram-v2
    [*] --> Criado
    Criado --> EmProcessamento : iniciar
    EmProcessamento --> Concluído : finalizar
    EmProcessamento --> Cancelado : cancelar
    Concluído --> [*]
    Cancelado --> [*]
```

### Exemplo Prático: Estados de Pedido

```mermaid
stateDiagram-v2
    [*] --> Carrinho
    
    Carrinho --> Pendente : Finalizar compra
    Pendente --> Pagamento : Confirmar dados
    
    Pagamento --> Aprovado : Pagamento OK
    Pagamento --> Recusado : Pagamento falhou
    
    Recusado --> Pendente : Tentar novamente
    Recusado --> Cancelado : Desistir
    
    Aprovado --> EmSeparação : Auto
    EmSeparação --> Enviado : Despachar
    Enviado --> Entregue : Confirmar entrega
    
    state Aprovado {
        [*] --> ValidandoEstoque
        ValidandoEstoque --> EstoqueOK
        EstoqueOK --> [*]
    }
    
    Entregue --> [*]
    Cancelado --> [*]
```

### Exemplo Prático: Ciclo de Vida de Issue

```mermaid
stateDiagram-v2
    [*] --> Aberta
    
    Aberta --> EmAndamento : Dev pega task
    Aberta --> Fechada : Duplicada/Inválida
    
    EmAndamento --> EmReview : Abrir PR
    EmAndamento --> Bloqueada : Encontrou impedimento
    
    Bloqueada --> EmAndamento : Resolveu bloqueio
    
    EmReview --> Aprovada : Code review OK
    EmReview --> EmAndamento : Changes requested
    
    Aprovada --> EmTeste : Deploy em staging
    
    EmTeste --> Concluída : QA aprovou
    EmTeste --> EmAndamento : Bug encontrado
    
    Concluída --> Fechada : Deploy em prod
    Fechada --> [*]
```

---

## Entity Relationship

### O que é?

Diagrama de relacionamento entre entidades (banco de dados).

### Quando usar?

- Modelar banco de dados
- Documentar schema
- Mostrar relacionamentos entre tabelas

### Sintaxe Básica

```mermaid
erDiagram
    USER ||--o{ ORDER : places
    ORDER ||--|{ ORDER_ITEM : contains
    PRODUCT ||--o{ ORDER_ITEM : "ordered in"
```

**Relacionamentos:**

- `||--||` : Um para um
- `||--o{` : Um para muitos (opcional)
- `||--|{` : Um para muitos (obrigatório)
- `}o--o{` : Muitos para muitos (opcional)
- `}|--|{` : Muitos para muitos (obrigatório)

### Exemplo Prático: E-commerce

```mermaid
erDiagram
    USER ||--o{ ORDER : places
    USER {
        int id PK
        string name
        string email UK
        string password
        datetime created_at
    }
    
    ORDER ||--|{ ORDER_ITEM : contains
    ORDER {
        int id PK
        int user_id FK
        float total
        string status
        datetime created_at
    }
    
    ORDER_ITEM }|--|| PRODUCT : references
    ORDER_ITEM {
        int id PK
        int order_id FK
        int product_id FK
        int quantity
        float price
    }
    
    PRODUCT ||--o{ ORDER_ITEM : "ordered in"
    PRODUCT {
        int id PK
        string name
        string description
        float price
        int stock
        int category_id FK
    }
    
    CATEGORY ||--o{ PRODUCT : contains
    CATEGORY {
        int id PK
        string name
        string slug UK
    }
```

### Exemplo Prático: Blog

```mermaid
erDiagram
    USER ||--o{ POST : writes
    USER ||--o{ COMMENT : writes
    
    POST ||--o{ COMMENT : has
    POST }o--o{ TAG : tagged_with
    
    USER {
        int id PK
        string username UK
        string email UK
        string bio
    }
    
    POST {
        int id PK
        int author_id FK
        string title
        text content
        datetime published_at
        int views
    }
    
    COMMENT {
        int id PK
        int post_id FK
        int user_id FK
        text content
        datetime created_at
    }
    
    TAG {
        int id PK
        string name UK
        string slug UK
    }
    
    POST_TAG {
        int post_id FK
        int tag_id FK
    }
```

---

## Gantt Chart

### O que é?

Cronograma mostrando tarefas ao longo do tempo.

### Quando usar?

- Planejar sprints
- Roadmaps
- Timelines de projeto

### Sintaxe Básica

```mermaid
gantt
    title Cronograma do Projeto
    dateFormat YYYY-MM-DD
    
    section Backend
    Setup inicial       :a1, 2024-01-01, 5d
    API endpoints       :a2, after a1, 10d
    Testes             :a3, after a2, 5d
    
    section Frontend
    Componentes        :b1, 2024-01-01, 15d
    Integração         :b2, after b1, 7d
    
    section Deploy
    Staging            :c1, after a3, 2d
    Produção          :c2, after c1, 1d
```

**Código:**

```
gantt
    title Cronograma do Projeto
    dateFormat YYYY-MM-DD
    
    section Backend
    Setup inicial       :a1, 2024-01-01, 5d
    API endpoints       :a2, after a1, 10d
    
    section Frontend
    Componentes        :b1, 2024-01-01, 15d
```

### Exemplo Prático: Sprint Planning

```mermaid
gantt
    title Sprint 23 - Jan/2024
    dateFormat YYYY-MM-DD
    
    section Planning
    Refinamento        :done, p1, 2024-01-02, 1d
    Planning           :done, p2, after p1, 1d
    
    section Desenvolvimento
    Feature Login      :active, d1, 2024-01-04, 5d
    Feature Dashboard  :d2, after d1, 5d
    Refactor API       :d3, 2024-01-04, 3d
    
    section Review
    Code Review        :r1, after d2, 2d
    QA Testing         :r2, after r1, 3d
    
    section Deploy
    Deploy Staging     :s1, after r2, 1d
    Deploy Prod        :s2, after s1, 1d
    
    section Retrospectiva
    Retro             :ret, after s2, 1d
```

---

## Dicas e Boas Práticas

### ✅ Faça

1. **Mantenha simples**

   ```
   ✅ 5-10 elementos por diagrama
   ❌ 50 elementos em um diagrama
   ```

2. **Use nomes claros**

   ```
   ✅ [Valida credenciais]
   ❌ [Proc1]
   ```

3. **Adicione contexto**

   ```
   ✅ {Usuario está autenticado?}
   ❌ {Check}
   ```

4. **Numere passos em sequências**

   ```
   ✅ U->>F: 1. Clica botão
   ❌ U->>F: Clica
   ```

5. **Quebre diagramas grandes**

   ```
   ✅ 1 diagrama por fluxo
   ❌ 1 diagrama com todos os fluxos
   ```

### ❌ Evite

1. **Diagramas muito complexos**
   - Se não cabe na tela, está grande demais
   - Quebre em múltiplos diagramas

2. **Falta de legendas**
   - Use `Note` para explicar
   - Adicione título descritivo

3. **Inconsistência**
   - Mantenha mesmo estilo
   - Use mesmos nomes para mesmos elementos

### Debugging

Se o diagrama não renderiza:

1. **Verifique sintaxe**

   ```
   ❌ flowchart TD
       A -> B    (seta errada)
   
   ✅ flowchart TD
       A --> B
   ```

2. **Verifique espaçamento**

   ```
   ❌ A-->B (sem espaços)
   ✅ A --> B
   ```

3. **Caracteres especiais**

   ```
   ❌ [Login & Senha]
   ✅ [Login e Senha]
   ```

4. **Teste online**
   - Use [Mermaid Live Editor](https://mermaid.live)

### Templates Prontos

#### Template: API Request Flow

```
sequenceDiagram
    participant C as Cliente
    participant API as Backend
    participant DB as Database
    
    C->>API: 1. Request
    API->>API: 2. Valida
    API->>DB: 3. Query
    DB-->>API: 4. Resultado
    API-->>C: 5. Response
```

#### Template: Decisão Simples

```
flowchart TD
    Start([Início]) --> Input[Recebe input]
    Input --> Valid{Válido?}
    Valid -->|Sim| Process[Processa]
    Valid -->|Não| Error[Retorna erro]
    Process --> End([Fim])
    Error --> End
```

#### Template: CRUD States

```
stateDiagram-v2
    [*] --> Criado : Create
    Criado --> Ativo : Ativar
    Ativo --> Editado : Update
    Editado --> Ativo : Salvar
    Ativo --> Inativo : Desativar
    Inativo --> Ativo : Reativar
    Ativo --> Excluído : Delete
    Excluído --> [*]
```

---

## Referências

- [Documentação Oficial Mermaid](https://mermaid.js.org/)
- [Mermaid Live Editor](https://mermaid.live) - Para testar
- [Mermaid CLI](https://github.com/mermaid-js/mermaid-cli) - Gerar imagens

---

## Próximos Passos

1. ✅ Teste cada tipo de diagrama
2. ✅ Use o Live Editor para praticar
3. ✅ Adicione diagramas às suas docs
4. ✅ Peça feedback do time

**Dúvidas?** Consulte a documentação oficial ou pergunte ao time!
