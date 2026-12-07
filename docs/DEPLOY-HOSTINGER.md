# Hostinger: deploy Git do Gamb WhatsApp Conect

> **Estado:** automação preparada, ainda não executada. O repositório precisa conter o código-fonte e a aplicação Node.js precisa ser configurada no painel da hospedagem.

## Fonte de verdade
- Repositório: https://github.com/gamberine/gamb-whatsapp-conect
- Pasta local informada pelo proprietário: `D:\ProjetosGit\gamb-whatsapp-conect` (**não acessível neste ambiente**).
- O ZIP MVP 1.2 da conversa é somente uma versão de referência, e pode não conter alterações locais mais recentes.
- Antes do primeiro deploy, publicar o código local na branch de desenvolvimento, revisar o PR #2 e integrar `main` após aprovação.

## Configurar o GitHub
Criar o ambiente `homologacao` e inserir os seguintes **secrets** de Actions:
- `HOSTINGER_HOST`: servidor SSH da hospedagem
- `HOSTINGER_USER`: usuário SSH
- `HOSTINGER_PORT`: porta SSH
- `HOSTINGER_SSH_PRIVATE_KEY`: chave privada dedicada ao deploy, sem reutilizar a chave pessoal
- `HOSTINGER_SSH_KNOWN_HOSTS`: chave pública do host verificada por canal confiável, sem usar `StrictHostKeyChecking=no`
- `HOSTINGER_APP_DIR`: diretório isolado `/home/<usuario>/.../gamb-whatsapp-conect`; **não usar public_html nem a raiz do WordPress**.

Execute manualmente Actions > Deploy Git to Hostinger (manual) > Run workflow, **depois** de concluir as precondições.
A automação falha se o código ainda não estiver versionado; em caso de sucesso, busca o SHA do commit e roda os testes no servidor.

## No servidor
- A hospedagem precisa oferecer Node.js >=20, Git, e aplicação Node gerenciada pelo hPanel ou equivalente.
- O script **sincroniza o código**; não cria subdomínio, DNS, HTTPS, proxy ou serviço Node.js no painel.
- Configurar `OPENAI_API_KEY` e `TRANSCRIPTION_MODEL` somente no ambiente do servidor, nunca em Git.
- Não expor diretamente a API `/api/transcribe` ao público: antes do uso público implementar autenticação, rate limit, limite de custo e validação adequada de origem.
- `server.mjs` usa `127.0.0.1` e precisa ser compatibilizado com o gerenciador Node/reverse proxy escolhido.
- Após publicação conferir URL, logs, HTTPS, importação de conversa, transcrição autorizada e fluxo de erro.

## Segurança
Nunca subir `.env`, chaves, banco de dados, conversas, arquivos de áudio de usuários ou tokens. Revisar `.gitignore` e histórico antes de publicar. Só declarar deploy concluído após verificar resposta HTTP do subdomínio e operação real.
