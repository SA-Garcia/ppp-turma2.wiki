# Plano e Estratégia de Testes Adaptada
_Basado na ISO-29119-3._

## 1. Épico e Estimativa Geral de Esforço em Testes

| Código | Descrição do Épico                                               | Esforço Estimado |
|--------|------------------------------------------------------------------|------------------|
| EP1    | Cadastro e Autenticação de Usuários                              | Médio            |
| EP2    | Gestão de Ocorrências                                            | Alto             |

## 2. User Stories e Estimativa de Esforço em Testes

| Código | Descrição da User Story                                                                 | Esforço |
|--------|----------------------------------------------------------------------------------------|---------|
| US1    | Como cidadão, quero me cadastrar informando nome, e-mail e senha                       | Baixo   |
| US2    | Como cidadão, quero fazer login                                                        | Baixo   |
| US3    | Como servidor público, quero me cadastrar informando nome, e-mail, senha e órgão       | Médio   |
| US4    | Como servidor público, quero fazer login                                               | Baixo   |
| US5    | Como cidadão autenticado, quero registrar uma nova ocorrência                          | Médio   |
| US6    | Como usuário autenticado, quero listar e buscar ocorrências por ID                     | Médio   |
| US7    | Como servidor público autenticado, quero alterar o status de uma ocorrência            | Alto    |
| US8    | Como usuário autenticado, quero consultar os tipos de ocorrência disponíveis           | Baixo   |
| US9    | Como servidor público autenticado, quero visualizar dados básicos de outros servidores | Baixo   |

## 3. Condições de Teste e Camadas

### Código da US: US1 - Cadastro de cidadão
| ID  | Condição                                              | Resultado Esperado                | Camada   |
|-----|-------------------------------------------------------|-----------------------------------|----------|
| 1.1 | Dados válidos                                         | Cadastro realizado (201)           | API      |
| 1.2 | E-mail já cadastrado                                  | Erro de validação (400)            | API      |
| 1.3 | Dados obrigatórios ausentes                           | Erro de validação (400)            | API      |

### Código da US: US2 - Login de cidadão
| ID  | Condição                                              | Resultado Esperado                | Camada   |
|-----|-------------------------------------------------------|-----------------------------------|----------|
| 2.1 | E-mail e senha corretos                               | Token JWT retornado (200)          | API      |
| 2.2 | Senha incorreta                                       | Erro de autenticação (401)         | API      |

### Código da US: US3 - Cadastro de servidor público
| ID  | Condição                                              | Resultado Esperado                | Camada   |
|-----|-------------------------------------------------------|-----------------------------------|----------|
| 3.1 | Dados válidos                                         | Cadastro realizado (201)           | API      |
| 3.2 | E-mail já cadastrado                                  | Erro de validação (400)            | API      |
| 3.3 | Dados obrigatórios ausentes                           | Erro de validação (400)            | API      |

### Código da US: US4 - Login de servidor público
| ID  | Condição                                              | Resultado Esperado                | Camada   |
|-----|-------------------------------------------------------|-----------------------------------|----------|
| 4.1 | E-mail e senha corretos                               | Token JWT retornado (200)          | API      |
| 4.2 | Senha incorreta                                       | Erro de autenticação (401)         | API      |

### Código da US: US5 - Registro de ocorrência
| ID  | Condição                                              | Resultado Esperado                | Camada   |
|-----|-------------------------------------------------------|-----------------------------------|----------|
| 5.1 | Dados válidos                                         | Ocorrência criada (201)            | API      |
| 5.2 | Tipo de ocorrência inválido                            | Erro de validação (400)            | API      |
| 5.3 | Não autenticado                                       | Erro de autenticação (401)         | API      |

### Código da US: US6 - Listar e buscar ocorrências
| ID  | Condição                                              | Resultado Esperado                | Camada   |
|-----|-------------------------------------------------------|-----------------------------------|----------|
| 6.1 | Autenticado                                           | Lista de ocorrências (200)         | API      |
| 6.2 | Não autenticado                                       | Erro de autenticação (401)         | API      |
| 6.3 | Buscar ID inexistente                                 | Erro de não encontrado (404)       | API      |

### Código da US: US7 - Alterar status de ocorrência
| ID  | Condição                                              | Resultado Esperado                | Camada   |
|-----|-------------------------------------------------------|-----------------------------------|----------|
| 7.1 | Servidor autenticado, status válido                   | Status alterado (200)              | API      |
| 7.2 | Cidadão autenticado                                   | Erro de permissão (403)            | API      |
| 7.3 | Status inválido                                       | Erro de validação (400)            | API      |

### Código da US: US8 - Consultar tipos de ocorrência
| ID  | Condição                                              | Resultado Esperado                | Camada   |
|-----|-------------------------------------------------------|-----------------------------------|----------|
| 8.1 | Qualquer usuário                                      | Lista de tipos (200)               | API      |

### Código da US: US9 - Visualizar dados de servidor público
| ID  | Condição                                              | Resultado Esperado                | Camada   |
|-----|-------------------------------------------------------|-----------------------------------|----------|
| 9.1 | Servidor autenticado                                  | Dados básicos retornados (200)     | API      |
| 9.2 | Cidadão autenticado                                   | Erro de permissão (403)            | API      |
| 9.3 | ID inexistente                                        | Erro de não encontrado (404)       | API      |
