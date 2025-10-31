# Critérios de Aceite

- O cadastro de cidadão só é permitido com nome, e-mail único e senha válidos.
- O cadastro de servidor público só é permitido com nome, e-mail único, senha e órgão válidos.
- O login retorna um token JWT válido para autenticação nas rotas protegidas.
- Apenas cidadãos autenticados podem registrar ocorrências.
- Apenas servidores públicos autenticados podem alterar o status de uma ocorrência.
- O status inicial de uma ocorrência é "aberto".
- Só servidores autenticados podem visualizar dados de outros servidores públicos (apenas id e org).
- Cidadãos não podem acessar dados de cadastro de servidores públicos.
- Não é permitido alterar o status de uma ocorrência para valores diferentes de "em andamento" ou "finalizado".
- Todos os endpoints protegidos exigem autenticação via JWT.
- Dados sensíveis (senha, e-mail de servidor) nunca são expostos em respostas.
- O sistema aceita múltiplos relatos para a mesma ocorrência (campo `reporterIds`).
- Dados são armazenados apenas em memória e são perdidos ao reiniciar o servidor.
