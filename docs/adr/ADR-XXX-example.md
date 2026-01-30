# ADR-001: Migrar de Sessions para JWT

**Status:** Aceito  
**Data:** 2024-01-15  
**Autores:** João Silva  
**Decisores:** Maria Santos (Tech Lead), Pedro Costa (Arquiteto)

---

## Contexto

Nosso sistema legado usa sessions em memória (express-session) para autenticação. Isso funcionava bem quando tínhamos apenas 1 servidor, mas agora estamos enfrentando problemas:

- Sistema cresceu para 3 instâncias rodando em paralelo
- Sessions não são compartilhadas entre instâncias
- Usuários são deslogados quando o load balancer muda a requisição de servidor
- Redis para compartilhar sessions seria outra dependência
- Time quer criar uma API REST que será consumida por mobile

**Qual parte do sistema está afetada:**
- Módulo de autenticação (`/src/auth`)
- Middleware de verificação de login (`/src/middleware/auth.js`)
- Todas as rotas que dependem de autenticação

---

## Decisão

**O que foi decidido:** Migrar autenticação de sessions para JWT (JSON Web Tokens)

**Por que essa escolha:**
- JWT é stateless - não precisa armazenar nada no servidor
- Funciona perfeitamente com múltiplas instâncias
- Ideal para APIs REST (que vamos criar para mobile)
- Padrão de mercado amplamente adotado
- Bibliotecas maduras disponíveis (jsonwebtoken)

---

## Alternativas Consideradas

### Alternativa 1: Redis para sessions compartilhadas
- **Prós:** 
  - Menor mudança no código existente
  - Mantém comportamento familiar
  - Fácil revogar sessions
- **Contras:** 
  - Adiciona dependência nova (Redis)
  - Ainda é stateful
  - Mais complexo para mobile API
  - Custo adicional de infraestrutura
- **Por que não escolhemos:** Adiciona complexidade e não resolve problema de API mobile de forma elegante

### Alternativa 2: OAuth2 + OpenID Connect
- **Prós:** 
  - Padrão enterprise
  - Suporta SSO
  - Muitos recursos
- **Contras:** 
  - Extremamente complexo para nossa necessidade
  - Requer serviço de autorização separado
  - Overkill para nosso caso de uso
  - Time não tem experiência
- **Por que não escolhemos:** Muito complexo para nosso cenário atual. Considerar no futuro se precisarmos SSO.

---

## Consequências

### Positivas
- ✅ Elimina problema de login perdido entre servidores
- ✅ Facilita escalar horizontalmente
- ✅ Simplifica implementação de API mobile
- ✅ Reduz carga no banco (menos queries de session)
- ✅ Tokens podem carregar claims úteis (userId, roles)

### Negativas / Trade-offs
- ❌ Tokens não podem ser revogados facilmente (precisamos implementar blacklist)
- ❌ Tokens podem ficar grandes se colocarmos muitos dados
- ❌ Precisa gerenciar expiração e refresh tokens
- ❌ Segurança depende de guardar secret adequadamente

### Riscos
- **Risco 1:** Secret vazado compromete todo sistema
  - **Mitigação:** Secret em variável de ambiente, rotação periódica, usar algoritmo RS256 (chave pública/privada) no futuro
  
- **Risco 2:** Usuários reclamarem de ser deslogados com expiração curta
  - **Mitigação:** Implementar refresh token, definir expiração de 24h inicialmente e ajustar baseado em feedback


## Referências

- [RFC-008: API REST para Mobile](RFC-008-api-mobile.md)
- [Issue #234: Usuários sendo deslogados](https://github.com/empresa/projeto/issues/234)
- [jsonwebtoken library](https://github.com/auth0/node-jsonwebtoken)
- [JWT.io - Introduction](https://jwt.io/introduction)
- [OWASP JWT Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/JSON_Web_Token_for_Java_Cheat_Sheet.html)

---

## Notas

- Secret atual será gerado com 256 bits de entropia
- Token expira em 24h, refresh token em 7 dias
- Implementar rotação de secret a cada 3 meses (criar reminder)
- Considerar migrar para RS256 (chave assimétrica) em 6 meses se crescermos mais
