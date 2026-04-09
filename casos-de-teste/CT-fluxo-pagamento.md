# CT-003 — Fluxo de Pagamento

## Informações Gerais

| Campo | Valor |
|-------|-------|
| **ID** | CT-003 |
| **Funcionalidade** | Fluxo de Pagamento |
| **Técnica** | Tabela de Decisão |
| **Criado por** | Mateus Alves da Cruz |
| **Data** | 2024 |

---

## Pré-condições

- Usuário logado no sistema
- Carrinho com pelo menos 1 item
- Dados de pagamento disponíveis para teste

---

## Tabela de Decisão

| Condição | R1 | R2 | R3 | R4 |
|----------|----|----|----|----|
| Usuário logado | ✅ | ✅ | ✅ | ❌ |
| Itens no carrinho | ✅ | ✅ | ❌ | ✅ |
| Dados de pagamento válidos | ✅ | ❌ | — | — |
| **Ação esperada** | **Pagamento aprovado** | **Erro no pagamento** | **Carrinho vazio** | **Redirecionar para login** |

---

## Casos de Teste

### CT-003-01 — Pagamento com dados válidos (R1)

| Campo | Valor |
|-------|-------|
| **Prioridade** | Alta |
| **Tipo** | Positivo |

**Passos:**
1. Logar com usuário válido
2. Adicionar item ao carrinho
3. Ir para o checkout
4. Preencher dados de cartão válido:
   - Número: `4111 1111 1111 1111`
   - Validade: `12/26`
   - CVV: `123`
5. Clicar em "Finalizar Pedido"

**Resultado Esperado:** Pagamento aprovado. Tela de confirmação com número do pedido exibida.

**Resultado Obtido:** ✅ Conforme esperado

---

### CT-003-02 — Pagamento com cartão inválido (R2)

| Campo | Valor |
|-------|-------|
| **Prioridade** | Alta |
| **Tipo** | Negativo |

**Passos:**
1. Logar com usuário válido
2. Adicionar item ao carrinho
3. Ir para o checkout
4. Preencher dados de cartão inválido:
   - Número: `1234 5678 9012 3456`
   - Validade: `01/20` (expirado)
   - CVV: `000`
5. Clicar em "Finalizar Pedido"

**Resultado Esperado:** Mensagem de erro: *"Pagamento não autorizado. Verifique os dados do cartão."*

**Resultado Obtido:** ✅ Conforme esperado

---

### CT-003-03 — Checkout com carrinho vazio (R3)

| Campo | Valor |
|-------|-------|
| **Prioridade** | Média |
| **Tipo** | Negativo |

**Passos:**
1. Logar com usuário válido
2. Acessar o checkout diretamente com carrinho vazio (via URL direta)

**Resultado Esperado:** Sistema redireciona para o carrinho com mensagem: *"Seu carrinho está vazio."*

**Resultado Obtido:** ✅ Conforme esperado

---

### CT-003-04 — Tentativa de checkout sem login (R4)

| Campo | Valor |
|-------|-------|
| **Prioridade** | Alta |
| **Tipo** | Negativo |

**Passos:**
1. Sem estar logado, tentar acessar a página de checkout diretamente via URL

**Resultado Esperado:** Redirecionamento para a página de login.

**Resultado Obtido:** ✅ Conforme esperado

---

### CT-003-05 — Campos obrigatórios de pagamento em branco

| Campo | Valor |
|-------|-------|
| **Prioridade** | Alta |
| **Tipo** | Negativo |

**Passos:**
1. Logar com usuário válido
2. Ir para o checkout com item no carrinho
3. Deixar campos de pagamento em branco
4. Clicar em "Finalizar Pedido"

**Resultado Esperado:** Campos obrigatórios sinalizados com erro antes do envio.

**Resultado Obtido:** ✅ Conforme esperado

---

## Resumo de Execução

| Total | Passou | Falhou | A verificar |
|-------|--------|--------|-------------|
| 5 | 5 | 0 | 0 |
