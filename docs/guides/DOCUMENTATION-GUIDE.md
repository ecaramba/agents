# Guia de Documentação Técnica

## Índice
1. [Introdução](#introdução)
2. [Quando usar cada tipo](#quando-usar-cada-tipo)
3. [ADR - Architecture Decision Records](#adr)
4. [RFC - Request for Comments](#rfc)
5. [Postmortem](#postmortem)
6. [Design Doc](#design-doc)
7. [Flow Documentation](#flow-documentation)
8. [Boas Práticas](#boas-práticas)

---

## Introdução

Este guia explica os 5 tipos de documentação técnica que usamos no time:

| Tipo | Para que serve | Quando criar |
|------|----------------|--------------|
| **ADR** | Registrar decisões arquiteturais importantes | Antes de fazer mudança estrutural |
| **RFC** | Propor e discutir novas funcionalidades | Antes de implementar algo grande |
| **Postmortem** | Aprender com incidentes e erros | Depois de um problema em produção |
| **Design Doc** | Documentar design técnico detalhado | Antes de desenvolver feature complexa |
| **Flow** | Documentar fluxos e processos do sistema | Para código legado ou processos críticos |

---

## Quando usar cada tipo

### Use ADR quando:
- ✅ Está escolhendo entre tecnologias (ex: MySQL vs PostgreSQL)
- ✅ Vai mudar padrões arquiteturais
- ✅ Está decidindo como refatorar código legado
- ✅ A decisão vai impactar o time por muito tempo

**Exemplos:**
- "Migrar autenticação de sessions para JWT"
- "Adotar microserviços para módulo de pagamentos"
- "Usar Redis para cache ao invés de memória local"

### Use RFC quando:
- ✅ Tem uma ideia de feature nova
- ✅ Quer feedback do time antes de começar
- ✅ Precisa alinhar com múltiplas pessoas
- ✅ A implementação vai demorar mais de 1 sprint

**Exemplos:**
- "Implementar sistema de notificações por email"
- "Criar API REST para integração com parceiros"
- "Adicionar sistema de permissões por role"

### Use Postmortem quando:
- ✅ Aconteceu um incidente em produção
- ✅ Sistema ficou fora do ar
- ✅ Bug crítico afetou usuários
- ✅ Quer evitar que o problema aconteça de novo

**Exemplos:**
- "Sistema ficou fora por 2 horas devido a falha no banco"
- "Bug causou perda de dados de 50 usuários"
- "Deploy quebrou produção na Black Friday"

### Use Design Doc quando:
- ✅ Vai implementar feature complexa
- ✅ Precisa detalhar arquitetura e componentes
- ✅ Quer documentar antes de começar a codar
- ✅ Feature tem várias integrações e dependências

**Exemplos:**
- "Sistema de processamento de pagamentos"
- "Módulo de geração de relatórios complexos"
- "Integração com gateway de pagamento"

### Use Flow quando:
- ✅ Precisa entender código legado
- ✅ Quer documentar processo existente
- ✅ Processo é crítico para o negócio
- ✅ Novo dev precisa entender fluxo complexo

**Exemplos:**
- "Fluxo de checkout e finalização de compra"
- "Processo de aprovação de crédito"
- "Fluxo de integração com ERP legado"

---

## ADR - Architecture Decision Records

### O que é?
Documento que registra **decisões importantes** sobre arquitetura do software. Serve como histórico do "por quê" fizemos algo de determinada forma.

### Quando criar?
**ANTES** de implementar uma mudança arquitetural significativa.

### Estrutura simples:
1. **Contexto:** Qual o problema?
2. **Decisão:** O que decidimos fazer?
3. **Alternativas:** O que mais consideramos?
4. **Consequências:** Quais os impactos (bons e ruins)?

### Exemplo real (resumido):

```markdown
# ADR-001: Usar JWT para autenticação

**Status:** Aceito
**Data:** 2024-01-15

## Contexto
Sistema atual usa sessions em memória. Não funciona bem com múltiplas 
instâncias da aplicação.

## Decisão
Migrar para JWT (JSON Web Tokens) para autenticação stateless.

## Alternativas Consideradas
- OAuth2: Muito complexo para nossa necessidade
- Manter sessions: Não escala

## Consequências
✅ Facilita escalar horizontalmente
✅ Mais simples para APIs
❌ Tokens não podem ser revogados facilmente
❌ Precisa cuidado com tempo de expiração
```

---

## RFC - Request for Comments

### O que é?
Proposta detalhada de uma nova funcionalidade ou mudança. Serve para **discussão e aprovação** antes de implementar.

### Quando criar?
**ANTES** de começar a desenvolver algo grande ou que afete outras pessoas.

### Estrutura simples:
1. **Resumo:** O que você quer fazer? (1 parágrafo)
2. **Motivação:** Por que fazer isso?
3. **Proposta:** Como vai funcionar?
4. **Alternativas:** Que outras opções existem?
5. **Plano de implementação:** Como e quando fazer?

### Exemplo real (resumido):

```markdown
# RFC-042: Sistema de Notificações por Email

**Status:** Em Revisão
**Autor:** João Silva

## Resumo
Implementar sistema para enviar emails transacionais (boas-vindas, 
recuperação de senha, alertas) usando serviço externo (SendGrid).

## Motivação
Hoje não temos como notificar usuários por email. Recebemos 20+ pedidos 
de suporte por semana de pessoas que não sabem se conta foi criada.

## Proposta
1. Integrar com SendGrid API
2. Criar templates de email
3. Implementar fila de envio com retry
4. Adicionar logs de envios

## Plano de Implementação
- Sprint 1: Setup SendGrid + templates
- Sprint 2: Implementar fila e retry
- Sprint 3: Testes e deploy gradual
```

---

## Postmortem

### O que é?
Análise de um incidente ou problema que aconteceu em produção. Foco em **aprender** e **evitar** que aconteça de novo.

### Quando criar?
**DEPOIS** de resolver um incidente em produção.

### Estrutura simples:
1. **O que aconteceu:** Resumo do problema
2. **Linha do tempo:** Hora a hora do incidente
3. **Causa raiz:** Por que aconteceu (use os 5 porquês)
4. **Como resolvemos:** O que fizemos
5. **Action items:** O que vamos fazer para evitar

### Exemplo real (resumido):

```markdown
# Postmortem: Sistema fora por 3 horas - 15/01/2024

**Severidade:** Crítica
**Duração:** 14:00 às 17:00

## Resumo
Banco de dados ficou sem espaço, causando falha total do sistema. 
1.500 usuários afetados.

## Linha do Tempo
| Hora | Evento |
|------|--------|
| 14:00 | Primeiros erros começaram |
| 14:05 | Sistema completamente fora |
| 14:10 | Alerta recebido |
| 14:30 | Causa identificada: disco cheio |
| 15:00 | Espaço liberado |
| 17:00 | Sistema restaurado |

## Causa Raiz (5 Porquês)
1. Por quê sistema caiu? → Banco de dados parou
2. Por quê banco parou? → Disco cheio
3. Por quê disco ficou cheio? → Tabela de logs muito grande
4. Por quê logs cresceram tanto? → Não tinha rotação
5. Por quê não tinha rotação? → Nunca foi configurado

**Causa raiz:** Falta de rotação de logs

## Action Items
- [ ] Implementar rotação automática de logs (João - 20/01)
- [ ] Adicionar alerta de disco >80% (Maria - 18/01)
- [ ] Documentar processo de limpeza (Pedro - 22/01)
```

---

## Design Doc

### O que é?
Documentação técnica **detalhada** de como uma funcionalidade será implementada. É o "blueprint" do código.

### Quando criar?
**ANTES** de começar a codar uma feature complexa.

### Estrutura simples:
1. **Objetivos:** O que queremos alcançar?
2. **Arquitetura:** Como vai funcionar? (use diagramas)
3. **Componentes:** Quais partes vamos criar?
4. **APIs:** Quais endpoints/interfaces?
5. **Dados:** Que tabelas/modelos?
6. **Testes:** Como vamos testar?

### Exemplo real (resumido):

```markdown
# Design Doc: Sistema de Relatórios

## Objetivos
- Gerar relatórios de vendas em PDF
- Processar assincronamente
- Notificar usuário quando pronto

## Arquitetura

```mermaid
flowchart LR
    A[Frontend] --> B[API]
    B --> C[Fila]
    C --> D[Worker]
    D --> E[Gerador PDF]
    E --> F[S3]
    D --> G[Email]
```

## Componentes

### ReportController
- **Responsabilidade:** Receber request de geração
- **Tecnologia:** Node.js/Express
- **Arquivo:** `src/controllers/ReportController.js`

### ReportWorker
- **Responsabilidade:** Processar fila e gerar PDF
- **Tecnologia:** Node.js/Bull
- **Arquivo:** `src/workers/ReportWorker.js`

## API

POST /api/v1/reports
```json
{
  "type": "sales",
  "startDate": "2024-01-01",
  "endDate": "2024-01-31"
}
```

Response:
```json
{
  "reportId": "abc123",
  "status": "processing"
}
```
```

---

## Flow Documentation

### O que é?
Documentação de um **fluxo ou processo** existente no sistema. Útil para entender código legado.

### Quando criar?
Quando você precisa **entender ou documentar** um processo já existente no código.

### Estrutura simples:
1. **Descrição:** O que esse fluxo faz?
2. **Pré-condições:** O que precisa estar pronto?
3. **Passo a passo:** Como funciona?
4. **Diagramas:** Fluxogramas e sequência
5. **Erros:** O que pode dar errado?

### Exemplo real (resumido):

```markdown
# Flow: Processo de Checkout

## Descrição
Fluxo completo desde adicionar produto ao carrinho até confirmar pagamento.

## Pré-condições
- [ ] Usuário logado
- [ ] Produto em estoque
- [ ] Método de pagamento cadastrado

## Fluxo Principal

```mermaid
flowchart TD
    Start([Usuário clica Finalizar]) --> A[Valida carrinho]
    A --> B[Calcula frete]
    B --> C[Processa pagamento]
    C --> D{Pagamento OK?}
    D -->|Sim| E[Confirma pedido]
    D -->|Não| F[Mostra erro]
    E --> End([Pedido criado])
    F --> End([Volta ao carrinho])
```

## Passo a passo

1. **Validar carrinho**
   - Arquivo: `src/services/CartService.js`
   - Verifica se produtos ainda existem
   - Verifica se há estoque

2. **Calcular frete**
   - Arquivo: `src/services/ShippingService.js`
   - Chama API dos Correios
   - Calcula prazo de entrega

3. **Processar pagamento**
   - Arquivo: `src/services/PaymentService.js`
   - Integra com gateway (Stripe)
   - Cria cobrança

## Erros Possíveis

### Erro: Produto sem estoque
- **Código:** `PRODUCT_OUT_OF_STOCK`
- **Tratamento:** Remove do carrinho, notifica usuário
- **Arquivo:** `CartService.js:linha 45`
```

---

## Boas Práticas

### ✅ Faça

1. **Seja objetivo e claro**
   - Evite textos longos e complexos
   - Use listas e bullet points
   - Vá direto ao ponto

2. **Use diagramas**
   - Uma imagem vale mais que mil palavras
   - Mermaid é seu amigo (veja guia de diagramas)
   - Fluxogramas simplificam muito

3. **Mantenha atualizado**
   - Documente ANTES de implementar
   - Atualize quando mudar
   - Revise periodicamente

4. **Link para contexto**
   - Referencie ADRs, RFCs relacionados
   - Link para issues/tickets
   - Aponte arquivos do código

5. **Exemplos reais**
   - Use dados reais (anonimizados)
   - Mostre código de verdade
   - Screenshots quando relevante

### ❌ Evite

1. **Documentação vaga**
   - ❌ "O sistema é rápido"
   - ✅ "Responde em menos de 200ms"

2. **Texto sem estrutura**
   - ❌ Um paragrafão gigante
   - ✅ Quebrado em seções e listas

3. **Diagramas complexos**
   - ❌ 20 caixas e 50 setas
   - ✅ Foco no essencial

4. **Assumir conhecimento**
   - ❌ "Todo mundo sabe o que é JWT"
   - ✅ Explique ou linke documentação

5. **Documentar o óbvio**
   - ❌ "Função soma() faz soma de dois números"
   - ✅ Documente o "por quê", não o "o quê"

---

## Dicas para Código Legado

### Começando do zero

Se você está documentando código legado pela primeira vez:

1. **Comece pequeno**
   - Escolha 1 fluxo crítico
   - Documente apenas esse
   - Aprenda o template
   - Expanda depois

2. **Priorize o crítico**
   - Processos de negócio principais
   - Partes que quebram com frequência
   - Código que ninguém entende

3. **Envolva o time**
   - Peça review
   - Faça pair documentation
   - Compartilhe o que aprendeu

### Mantendo a disciplina

1. **Documente nas PRs**
   - Mudança grande? → Precisa doc
   - Nova feature? → Precisa RFC ou Design Doc
   - Bug crítico? → Precisa Postmortem

2. **Torne parte do processo**
   - Checklist do PR: "Tem documentação?"
   - Definition of Done: "Feature documentada"
   - Code review: Revise doc também

3. **Celebre boas docs**
   - Reconheça quem documenta bem
   - Compartilhe exemplos bons
   - Torne isso valorizado no time

---

## Próximos Passos

1. ✅ Leia este guia
2. ✅ Veja o [Guia de Diagramas Mermaid](MERMAID-GUIDE.md)
3. ✅ Escolha 1 template e experimente
4. ✅ Peça feedback do time
5. ✅ Itere e melhore

---

## Referências

- Templates disponíveis em `/templates`
- Exemplos reais em `/examples` (se disponível)
- [Mermaid Documentation](https://mermaid.js.org/)
- [ADR GitHub org](https://adr.github.io/)

---

**Dúvidas?** Chame o Tech Lead ou abra uma discussão no time!
