# 📚 Documentação Técnica do Sistema

Este diretório contém a **documentação técnica essencial** do sistema.

Este material foi pensado para:
- Times que **não têm hábito de documentar**
- Sistemas **legados**
- Uso prático no dia a dia (sem burocracia)


> Regra de ouro:
> **Documentação simples, curta e honesta é melhor do que nenhuma documentação.**

## 📂 Estrutura

```
/docs
  /adr          → Decisões importantes já tomadas
  /rfc          → Propostas antes de implementar
  /design       → Como algo será implementado
  /flows        → Como o sistema funciona hoje
  /postmortems  → Incidentes e aprendizados
```
## 🎯 Quando usar cada template?

| Template | Quando usar | Exemplo |
|----------|-------------|---------|
| **ADR** | Decidir arquitetura/tecnologia | "Migrar de MySQL para PostgreSQL" |
| **RFC** | Propor feature nova | "Sistema de notificações por email" |
| **Postmortem** | Depois de incidente | "Sistema fora do ar por 3 horas" |
| **Design Doc** | Antes de codar algo complexo | "Módulo de pagamentos recorrentes" |
| **Flow** | Documentar código legado | "Processo de fechamento de pedido" |

💡 **Dica:** Em caso de dúvida, leia o `guides/DOCUMENTATION-GUIDE.md` - ele explica tudo!


## 📌 Como usar no dia a dia
- Mudança grande → RFC
- Decisão tomada → ADR
- Implementação complexa → Design Doc
- Código legado confuso → Flow Doc
- Incidente → Postmortem

Todos os arquivos são Markdown e funcionam bem no **GitHub/GitLab**.
Diagramas devem usar **Mermaid**.

## ⚡ Quick Start - 5 minutos

### Cenário: Você quer documentar um fluxo existente

1. **Copie o template:**
   ```bash
   cp templates/FLOW-template.md docs/flows/FLOW-001-nome-do-fluxo.md
   ```

2. **Abra e preencha as seções:**
   - Descrição (o que o fluxo faz?)
   - Pré-condições (o que precisa estar pronto?)
   - Diagrama (use Mermaid - veja `guides/MERMAID-GUIDE.md`)
   - Passo a passo
   - Erros possíveis

3. **Compartilhe com o time:**
   - Commit e abra PR
   - Peça review
   - Aprenda e itere

---

## 🎨 Exemplos de Diagramas Mermaid

### Fluxograma Simples
```mermaid
flowchart TD
    Start([Início]) --> A[Passo 1]
    A --> B{Decisão?}
    B -->|Sim| C[Passo 2a]
    B -->|Não| D[Passo 2b]
    C --> End([Fim])
    D --> End
```

### Diagrama de Sequência
```mermaid
sequenceDiagram
    participant U as Usuário
    participant B as Backend
    participant DB as Database
    
    U->>B: Request
    B->>DB: Query
    DB-->>B: Result
    B-->>U: Response
```

💡 **Veja muito mais exemplos no** `guides/MERMAID-GUIDE.md`!

---

## ✅ Boas Práticas

### ✅ FAÇA:
- Seja objetivo e direto
- Use listas e bullet points
- Adicione diagramas (vale muito a pena!)
- Inclua exemplos reais
- Mantenha atualizado

### ❌ EVITE:
- Textos enormes e complexos
- Documentar o óbvio
- Diagramas muito complexos
- Assumir que todos sabem tudo
- Deixar desatualizado


## 💬 Perguntas Frequentes

### "Preciso usar TODOS os templates?"
**R:** Não! Comece com 1 ou 2 que façam mais sentido para seu contexto.

### "Meu time não tem costume de documentar, como convencer?"
**R:** Comece pequeno. Documente 1 fluxo crítico e mostre o valor. Incorpore no processo gradualmente.

### "Template é muito grande, posso simplificar?"
**R:** Sim! Os templates são completos de propósito, mas sinta-se livre para remover seções que não fazem sentido.

### "Como sei qual template usar?"
**R:** Leia a tabela "Quando usar cada template" neste README ou consulte o guia completo em `guides/DOCUMENTATION-GUIDE.md`.

### "Diagramas são obrigatórios?"
**R:** Não são obrigatórios, mas são MUITO recomendados. Uma imagem vale mais que mil palavras!

### "Posso usar em português?"
**R:** Sim! Os templates são em português propositalmente. Se preferir inglês, basta traduzir.

## 🛠️ Ferramentas Úteis

### Editores Markdown
- **VS Code** com extensão "Markdown All in One"
- **Typora** - Editor visual bonito
- **Obsidian** - Ótimo para organizar docs

### Visualizar Diagramas Mermaid
- [Mermaid Live Editor](https://mermaid.live) - Teste seus diagramas online
- [VS Code extensão "Mermaid Preview"] (https://marketplace.visualstudio.com/items?itemName=vstirbu.vscode-mermaid-preview)
- GitHub/GitLab renderizam automaticamente



## 📚 Recursos Adicionais

### Documentação
- [Markdown Guide](https://www.markdownguide.org/)
- [Mermaid Docs](https://mermaid.js.org/)
- [ADR GitHub Org](https://adr.github.io/)

### Artigos Recomendados
- [Como Criamos Alinhamento, Reduzimos Reuniões e Aceleramos Decisões Técnicas](https://www.linkedin.com/pulse/uma-hist%C3%B3ria-sobre-crescimento-caos-aprendizado-e-redu%C3%A7%C3%A3o-rojas-oldff/?trackingId=V%2FxUUy7PSDm8a%2Bz2j%2BtfLw%3D%3D)
- "Why Write ADRs" - https://adr.github.io/
- "Writing Good Documentation" - https://documentation.divio.com/
- [text](https://github.com/joelparkerhenderson/architecture-decision-record?tab=readme-ov-file#what-is-an-architecture-decision-record)
