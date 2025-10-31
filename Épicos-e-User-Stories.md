## Épico 1: Cadastro e Autenticação de Usuários
- Como cidadão ou servidor público, quero me cadastrar e autenticar na API para acessar funcionalidades conforme meu perfil.

### User Stories
- **US1:** Como cidadão, quero me cadastrar informando nome, e-mail e senha para poder registrar ocorrências.
- **US2:** Como cidadão, quero fazer login para acessar funcionalidades protegidas.
- **US3:** Como servidor público, quero me cadastrar informando nome, e-mail, senha e órgão para poder atuar na gestão de ocorrências (rota restrita).
- **US4:** Como servidor público, quero fazer login para acessar funcionalidades restritas a servidores.

## Épico 2: Gestão de Ocorrências
- Como usuário autenticado, quero registrar, consultar e acompanhar ocorrências de segurança pública.

### User Stories
- **US5:** Como cidadão autenticado, quero registrar uma nova ocorrência informando tipo, descrição e localização.
- **US6:** Como usuário autenticado, quero listar e buscar ocorrências por ID para acompanhar o status.
- **US7:** Como servidor público autenticado, quero alterar o status de uma ocorrência para "em andamento" ou "finalizado".
- **US8:** Como usuário autenticado, quero consultar os tipos de ocorrência disponíveis.
- **US9:** Como servidor público autenticado, quero visualizar dados básicos de outros servidores públicos.
