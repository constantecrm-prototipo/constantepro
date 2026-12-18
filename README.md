# constante.pro

CRM imobiliário do Artur Constante — https://constante.pro

## Como funciona

- **Front-end:** `index.html` único (Estação + Meu CRM em `/crm`), publicado no GitHub Pages com o domínio do arquivo `CNAME`.
- **Dados:** a fonte oficial é a planilha do Google do Artur. O navegador guarda apenas uma cópia temporária (cache/fila) para abrir rápido e não perder alterações sem internet.
- **Back-end:** um App da Web do Google Apps Script (Sheets + Drive), chamado pelo front-end com token de sessão. Ações usadas pelo código incluem `entrar`, `carregar`, `salvar`, `agenda_ler`, `pasta` e troca/definição de senha.
- **Agenda:** compromissos são lidos do Google Agenda e mostrados junto com as visitas do CRM; ao salvar uma visita, o sistema sincroniza com o Google Agenda pelo back-end.
- **Backup:** exportação JSON/Excel pela tela "Backup dos dados"; a restauração por JSON substitui os dados atuais.

## Integrações em andamento (Muse)

1. Backup automático e proteção dos dados da planilha.
2. Captura automática de leads (site, Instagram, WhatsApp) para a etapa Novo Lead.
3. Cruzamento cliente × imóvel e retornos de clientes sem contato há mais de 7 dias.

## Cuidados ao alterar

- Antes de subir uma atualização, baixe um backup JSON do sistema.
- Mudanças no modelo de dados exigem incrementar `DATA_VERSION` no `index.html`.
- Nunca coloque senhas ou tokens novos neste repositório.
