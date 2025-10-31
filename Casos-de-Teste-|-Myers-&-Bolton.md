# Casos de Teste Detalhados

Este documento apresenta casos de teste para a API de Incidentes de Segurança Pública, elaborados com base nas abordagens de Glenford Myers (testes estruturados, positivos e negativos) e Michael Bolton (testes exploratórios, contexto e questionamento).

## 1. Cadastro e Login de Cidadão

### 1.1 Cadastro de cidadão (positivo)
- **Pré-condição:** Nenhum usuário cadastrado com o e-mail informado.
- **Ação:** Enviar POST `/api/users/register` com nome, e-mail e senha válidos.
- **Resultado esperado:** Status 201, resposta contém id, name, email, role.

### 1.2 Cadastro de cidadão (negativo - e-mail já cadastrado)
- **Pré-condição:** Usuário já cadastrado com o e-mail.
- **Ação:** Enviar POST `/api/users/register` com mesmo e-mail.
- **Resultado esperado:** Status 400, mensagem de erro adequada.

### 1.3 Login de cidadão (positivo)
- **Pré-condição:** Usuário cadastrado.
- **Ação:** Enviar POST `/api/users/login` com e-mail e senha corretos.
- **Resultado esperado:** Status 200, resposta contém token JWT.

### 1.4 Login de cidadão (negativo - senha incorreta)
- **Pré-condição:** Usuário cadastrado.
- **Ação:** Enviar POST `/api/users/login` com senha incorreta.
- **Resultado esperado:** Status 401, mensagem de erro adequada.

## 2. Cadastro, Login e Visualização de Servidor Público

### 2.1 Cadastro de servidor público (positivo)
- **Pré-condição:** Nenhum servidor cadastrado com o e-mail informado.
- **Ação:** Enviar POST `/api/officials/register` com dados válidos.
- **Resultado esperado:** Status 201, resposta contém id, name, email, org, role.

### 2.2 Cadastro de servidor público (negativo - e-mail já cadastrado)
- **Pré-condição:** Servidor já cadastrado com o e-mail.
- **Ação:** Enviar POST `/api/officials/register` com mesmo e-mail.
- **Resultado esperado:** Status 400, mensagem de erro adequada.

### 2.3 Login de servidor público (positivo)
- **Pré-condição:** Servidor cadastrado.
- **Ação:** Enviar POST `/api/officials/login` com e-mail e senha corretos.
- **Resultado esperado:** Status 200, resposta contém token JWT.

### 2.4 Visualização de cadastro de servidor (positivo)
- **Pré-condição:** Servidor autenticado.
- **Ação:** Enviar GET `/api/officials/{id}` com token de servidor.
- **Resultado esperado:** Status 200, resposta contém apenas id e org do servidor.

### 2.5 Visualização de cadastro de servidor (negativo - cidadão)
- **Pré-condição:** Cidadão autenticado.
- **Ação:** Enviar GET `/api/officials/{id}` com token de cidadão.
- **Resultado esperado:** Status 403, mensagem de erro adequada.

## 3. Ocorrências e Incidentes

### 3.1 Criar incidente (positivo)
- **Pré-condição:** Cidadão autenticado.
- **Ação:** Enviar POST `/api/incidents` com dados válidos.
- **Resultado esperado:** Status 201, resposta contém dados do incidente, status "aberto".

### 3.2 Criar incidente (negativo - tipo inválido)
- **Pré-condição:** Cidadão autenticado.
- **Ação:** Enviar POST `/api/incidents` com tipo inexistente.
- **Resultado esperado:** Status 400, mensagem de erro adequada.

### 3.3 Listar tipos de ocorrência
- **Ação:** Enviar GET `/api/incidents/types`.
- **Resultado esperado:** Status 200, lista de tipos de ocorrência.

### 3.4 Listar incidentes (autenticado)
- **Ação:** Enviar GET `/api/incidents` com token válido.
- **Resultado esperado:** Status 200, lista de incidentes.

### 3.5 Buscar incidente por ID (positivo)
- **Pré-condição:** Incidente existente.
- **Ação:** Enviar GET `/api/incidents/{id}` com token válido.
- **Resultado esperado:** Status 200, dados do incidente.

### 3.6 Buscar incidente por ID (negativo - inexistente)
- **Ação:** Enviar GET `/api/incidents/{id}` com ID inexistente.
- **Resultado esperado:** Status 404, mensagem de erro adequada.

### 3.7 Alterar status do incidente (positivo)
- **Pré-condição:** Servidor autenticado, incidente existente.
- **Ação:** Enviar PATCH `/api/incidents/{id}/status` com novo status válido.
- **Resultado esperado:** Status 200, status do incidente alterado.

### 3.8 Alterar status do incidente (negativo - cidadão)
- **Pré-condição:** Cidadão autenticado, incidente existente.
- **Ação:** Enviar PATCH `/api/incidents/{id}/status`.
- **Resultado esperado:** Status 403, mensagem de erro adequada.

### 3.9 Alterar status do incidente (negativo - status inválido)
- **Pré-condição:** Servidor autenticado, incidente existente.
- **Ação:** Enviar PATCH `/api/incidents/{id}/status` com status inválido.
- **Resultado esperado:** Status 400, mensagem de erro adequada.

## 4. Testes Exploratórios e Contextuais

- Tentar acessar endpoints protegidos sem token (espera 401).
- Tentar cadastrar usuário/servidor com dados faltantes (espera 400).
- Tentar criar incidente sem autenticação (espera 401).
- Tentar visualizar cadastro de servidor inexistente (espera 404).
- Verificar se múltiplos cidadãos podem reportar o mesmo incidente (campo `reporterIds`).
- Verificar se dados sensíveis (senha, email de servidor) nunca são expostos em respostas.

---
Esses casos cobrem cenários positivos, negativos, de fluxo alternativo e exploratório, promovendo qualidade e robustez ao sistema.
