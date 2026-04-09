# CT-001 — Login de Usuário

## Informações Gerais

| Campo | Valor |
|-------|-------|
| **ID** | CT-001 |
| **Funcionalidade** | Login |
| **Técnica** | Caixa Preta + Análise de Valor Limite |
| **Criado por** | Mateus Alves da Cruz |
| **Data** | 2024 |

---

## Pré-condições

- Usuário cadastrado no sistema
- Acesso à página de login
- Navegador atualizado (Chrome, Firefox ou Edge)

---

## Casos de Teste

### CT-001-01 — Login com credenciais válidas

| Campo | Valor |
|-------|-------|
| **Prioridade** | Alta |
| **Tipo** | Positivo |

**Passos:**
1. Acessar a página de login
2. Inserir e-mail válido: `usuario@teste.com`
3. Inserir senha válida: `Senha@123`
4. Clicar em "Entrar"

**Resultado Esperado:** Usuário redirecionado para o dashboard com sucesso.

**Resultado Obtido:** ✅ Conforme esperado

---

### CT-001-02 — Login com senha incorreta

| Campo | Valor |
|-------|-------|
| **Prioridade** | Alta |
| **Tipo** | Negativo |

**Passos:**
1. Acessar a página de login
2. Inserir e-mail válido: `usuario@teste.com`
3. Inserir senha incorreta: `senhaerrada`
4. Clicar em "Entrar"

**Resultado Esperado:** Mensagem de erro clara: *"E-mail ou senha incorretos."*

**Resultado Obtido:** ✅ Conforme esperado

---

### CT-001-03 — Login com e-mail inválido

| Campo | Valor |
|-------|-------|
| **Prioridade** | Média |
| **Tipo** | Negativo |

**Passos:**
1. Acessar a página de login
2. Inserir e-mail inválido: `usuariosemarroba.com`
3. Inserir qualquer senha
4. Clicar em "Entrar"

**Resultado Esperado:** Campo e-mail sinalizado com erro de formato antes do envio.

**Resultado Obtido:** ✅ Conforme esperado

---

### CT-001-04 — Login com campos vazios

| Campo | Valor |
|-------|-------|
| **Prioridade** | Média |
| **Tipo** | Negativo |

**Passos:**
1. Acessar a página de login
2. Deixar e-mail e senha em branco
3. Clicar em "Entrar"

**Resultado Esperado:** Mensagem indicando que os campos são obrigatórios.

**Resultado Obtido:** ✅ Conforme esperado

---

### CT-001-05 — Limite de tentativas de login (Análise de Valor Limite)

| Campo | Valor |
|-------|-------|
| **Prioridade** | Alta |
| **Tipo** | Negativo |

**Passos:**
1. Realizar 3 tentativas de login com senha incorreta
2. Na 4ª tentativa, verificar comportamento do sistema
3. Na 5ª tentativa, verificar se conta é bloqueada

**Resultado Esperado:** Após 5 tentativas, exibir aviso de bloqueio temporário ou captcha.

**Resultado Obtido:** ⚠️ A verificar — sistema não apresentou bloqueio após 5 tentativas

---

### CT-001-06 — Funcionalidade "Esqueci minha senha"

| Campo | Valor |
|-------|-------|
| **Prioridade** | Média |
| **Tipo** | Positivo |

**Passos:**
1. Acessar a página de login
2. Clicar em "Esqueci minha senha"
3. Inserir e-mail cadastrado
4. Verificar recebimento do e-mail de recuperação

**Resultado Esperado:** E-mail de redefinição enviado em até 2 minutos.

**Resultado Obtido:** ✅ Conforme esperado

---

## Resumo de Execução

| Total | Passou | Falhou | A verificar |
|-------|--------|--------|-------------|
| 6 | 5 | 0 | 1 |
