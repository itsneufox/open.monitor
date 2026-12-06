# open.monitor

[English](README.md) | Português (Brasil)

[![open.mp](https://img.shields.io/badge/open.mp-✔-green.svg)](https://www.open.mp/)
[![SA-MP](https://img.shields.io/badge/SA--MP-✔-green.svg)](https://www.sa-mp.mp/)
[![License](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

Bot de Discord para monitorar servidores SA-MP e open.mp.

## Funcionalidades

- Monitora o seu servidor SA-MP/open.mp
- Atualiza canais do Discord com a contagem de jogadores ao vivo
- Mostra o status do servidor com informações dos jogadores e banners
- Gera gráficos diários de atividade dos jogadores

## Requisitos

- Um bot de Discord (crie um no [Discord Developer Portal](https://discord.com/developers/applications))
- Docker e Docker Compose

## Instalação

1. Clone e configure:

   ```bash
   git clone https://github.com/itsneufox/open.monitor.git
   cd open.monitor
   cp .env.example .env
   ```

2. Edite o `.env` com o token do seu bot e os dados do banco. Com Docker Compose você também precisa adicionar `MYSQL_ROOT_PASSWORD` e `MYSQL_PASSWORD`: o compose usa essas variáveis no container do MySQL e monta o `DATABASE_URL` do bot a partir delas.

3. Rode com Docker:

   ```bash
   docker compose up -d
   ```

### Variáveis de ambiente

| Variável | Obrigatória | Para que serve |
|----------|-------------|----------------|
| `TOKEN` | Sim | Token do bot no Discord |
| `CLIENT_ID` | Sim | ID da aplicação (bot) no Discord |
| `DATABASE_URL` | Sim | String de conexão do MySQL (o Docker Compose define pra você) |
| `OWNER_ID` | Sim | Seu ID de usuário no Discord, para os comandos exclusivos do dono |
| `OWNER_GUILD_ID` | Não | Servidor onde os comandos do dono são registrados. Sem ele, esses comandos não são registrados |
| `WEBHOOK_LOG_URL` | Não | Webhook do Discord que recebe os logs do bot. Deixe vazio para desativar |
| `SECURITY_LOG_GUILD_ID`, `SECURITY_LOG_CHANNEL_ID` | Não | Onde os erros de consulta aos servidores são registrados. Precisa dos dois para ativar |

### Permissões do bot

O bot precisa de:

- Enviar Mensagens
- Inserir Links
- Anexar Arquivos
- Gerenciar Canais (para os nomes dos canais de voz)

## Uso

### Comandos

- `/manage`: painel de gerenciamento com o assistente Setup Server, seletores de canal e controles do monitoramento
- `/status`: embed público com o status do servidor, com consulta nova opcional (`fresh:true`)
- `/players`: quem está online agora
- `/chart`: gráfico de atividade dos últimos 30 dias, montado a partir das consultas feitas a cada 2 minutos
- `/help`: central de ajuda efêmera com detalhes de cada comando
- `/reportbug`: manda o usuário para as [issues no GitHub](https://github.com/itsneufox/open.monitor/issues)

Exclusivos do dono:

- `/update`: força a atualização do status ou dos canais de voz, em um servidor ou em todos
- `/maintenance`: limpa dados antigos ou corrige entradas no banco
- `/panel`: posta uma mensagem fixa com o painel de controle do admin
- `/ban`, `/reboot`, `/debug`: ferramentas restritas ao dono do bot

### Intervalos de atualização

- Embeds de status: a cada 2 minutos
- Canais de voz: a cada 2 minutos
- Gráficos: todo dia à meia-noite (UTC)

### Backups

Um perfil opcional do Docker Compose faz backups diários e compactados do MySQL e envia para um bucket privado do Cloudflare R2. Preencha as variáveis `R2_*` e `BACKUP_*` no `.env` e suba com:

```bash
docker compose --profile backup up -d
```

Ou descomente `COMPOSE_PROFILES=backup` no `.env` para que um `docker compose up -d` normal já inclua o backup.

### Termos e privacidade

Veja [ToS.md](ToS.md) e [privacy-policy.md](privacy-policy.md).

### Suporte

Abra uma issue no GitHub se algo quebrar.

## Licença

Este projeto está licenciado sob a MIT License. Veja [LICENSE](LICENSE).
