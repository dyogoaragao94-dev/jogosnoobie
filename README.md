# MINIGAMES HUB — Discord Activity starter

Primeira versão visual e jogável do projeto. Inclui Tic Tac Toe local (dois jogadores no mesmo aparelho), Snake, Pedra/Papel/Tesoura contra CPU e Campo Minado.

## Requisitos
- Node.js LTS instalado
- Uma aplicação criada no Discord Developer Portal

## Rodar localmente
1. Extraia o ZIP.
2. Abra um terminal dentro da pasta `minigames-hub`.
3. Execute `npm install`.
4. Copie `.env.example` para `.env`.
5. Coloque o Client ID da aplicação em `VITE_DISCORD_CLIENT_ID`.
6. Execute `npm run dev`.
7. Abra o endereço local exibido pelo Vite.

## Integração Discord
O projeto inicializa `@discord/embedded-app-sdk` quando o Client ID está configurado. Para abrir dentro do Discord, ainda será necessário configurar uma URL HTTPS/túnel e o URL Mapping no Developer Portal, ativar Activities e testar pelo App Launcher.

Documentação oficial:
- https://docs.discord.com/developers/activities/overview
- https://docs.discord.com/developers/activities/building-an-activity

## Próxima etapa
Conectar o modo multiplayer real. O Tic Tac Toe já tem uma versão local de dois jogadores, mas ainda não sincroniza entre dispositivos. Para multiplayer entre membros diferentes, adicionar servidor e salas compartilhadas usando o `instanceId` da Activity.
