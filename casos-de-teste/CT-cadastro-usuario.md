# CT-002 — Cadastro de Usuário

## Informações Gerais

| Campo | Valor |
|-------|-------|
| **ID** | CT-002 |
| **Funcionalidade** | Cadastro de Usuário |
| **Técnica** | Partição de Equivalência |
| **Criado por** | Mateus Alves da Cruz |
| **Data** | 2024 |

---

## Pré-condições

- Acesso à página de cadastro
- E-mail ainda não cadastrado no sistema

---

## Partições de Equivalência — Campo E-mail

| Classe | Tipo | Exemplo |
|--------|------|---------|
| E-mail com formato válido | Válida | `usuario@email.com` |
| E-mail sem @ | Inválida | `usuarioemail.com` |
| E-mail sem domínio | Inválida | `usuario@` |
| Campo vazio | Inválida | `` |
| E-mail já cadastrado | Inválida | `existente@email.com` |

---

## Partições de Equivalência — Campo Senha

| Classe | Tipo | Exemplo |
|--------|------|---------|
| Senha entre 8 e 20 caracteres com maiúscula e número | Válida | `Senha@123` |
| Senha com menos de 8 caracteres | Inválida | `Ab1@` |
| Senha sem letra maiúscula | Inválida | `senha@123` |
| Senha sem número | Inválida | `Senha@abc` |
| Campo vazio | Inválida | `` |

---

## Casos de Teste

### CT-002-01 — Cadastro com todos os dados válidos

| Campo | Valor |
|-------|-------|
| **Prioridade** | Alta |
| **Tipo** | Positivo |

**Passos:**
1. Acessar a página de cadastro
2. Preencher nome: `Mateus Teste`
3. Preencher e-mail: `mateus.teste@email.com`
4. Preencher senha: `Senha@123`
5. Confirmar senha: `Senha@123`
6. Clicar em "Cadastrar"

**Resultado Esperado:** Cadastro realizado. Redirecionamento ou mensagem de confirmação.

**Resultado Obtido:** ✅ Conforme esperado

---

### CT-002-02 — Cadastro com e-mail inválido (sem @)

| Campo | Valor |
|-------|-------|
| **Prioridade** | Alta |
| **Tipo** | Negativo |

**Passos:**
1. Preencher e-mail: `mateusemail.com`
2. Preencher demais campos corretamente
3. Clicar em "Cadastrar"

**Resultado Esperado:** Campo e-mail sinalizado com erro de formato.

**Resultado Obtido:** ✅ Conforme esperado

---

### CT-002-03 — Cadastro com e-mail já existente

| Campo | Valor |
|-------|-------|
| **Prioridade** | Alta |
| **Tipo** | Negativo |

**Passos:**
1. Preencher e-mail já cadastrado: `existente@email.com`
2. Preencher demais campos corretamente
3. Clicar em "Cadastrar"

**Resultado Esperado:** Mensagem: *"E-mail já cadastrado. Faça login ou use outro e-mail."*

**Resultado Obtido:** ✅ Conforme esperado

---

### CT-002-04 — Senha com menos de 8 caracteres

| Campo | Valor |
|-------|-------|
| **Prioridade** | Média |
| **Tipo** | Negativo |

**Passos:**
1. Preencher senha: `Ab1@`
2. Preencher demais campos corretamente
3. Clicar em "Cadastrar"

**Resultado Esperado:** Campo senha sinalizado: *"A senha deve ter no mínimo 8 caracteres."*

**Resultado Obtido:** ✅ Conforme esperado

---

### CT-002-05 — Senhas diferentes na confirmação

| Campo | Valor |
|-------|-------|
| **Prioridade** | Alta |
| **Tipo** | Negativo |

**Passos:**
1. Preencher senha: `Senha@123`
2. Preencher confirmação: `Senha@456`
3. Clicar em "Cadastrar"

**Resultado Esperado:** Mensagem: *"As senhas não conferem."*

**Resultado Obtido:** ✅ Conforme esperado

---

### CT-002-06 — Campos obrigatórios em branco

| Campo | Valor |
|-------|-------|
| **Prioridade** | Média |
| **Tipo** | Negativo |

**Passos:**
1. Deixar todos os campos em branco
2. Clicar em "Cadastrar"

**Resultado Esperado:** Todos os campos obrigatórios sinalizados com erro.

**Resultado Obtido:** ✅ Conforme esperado

---

## Resumo de Execução

| Total | Passou | Falhou | A verificar |
|-------|--------|--------|-------------|
| 6 | 6 | 0 | 0 |
