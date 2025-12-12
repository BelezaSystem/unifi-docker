# Unifi Network Application (linuxserver) com Docker Compose

Este repositório contém um `docker-compose.yml` para subir o Unifi Network Application usando a imagem da LinuxServer.io e um banco MongoDB externo.

Link oficial da imagem: https://hub.docker.com/r/linuxserver/unifi-network-application

## Requisitos
- Docker e Docker Compose instalados
- Sistema operacional compatível (Windows, Linux, macOS)
- Porta `8443` livre no host

## Estrutura
- `docker-compose.yml`: serviços `unifi` e `unifi-db`
- `./config`: dados persistentes do Unifi
- `./data`: dados persistentes do MongoDB
- `init-mongo.sh`: script para criar o usuário do Unifi no MongoDB

## Como usar
- No diretório do projeto: `docker compose up -d`
- Acesse a interface: `https://localhost:8443` (aceite o certificado autoassinado)
- Logs:
  - `docker logs -f unifi-network-application`
  - `docker logs -f unifi-db`

## Variáveis importantes
- Altere senhas padrão no `docker-compose.yml`:
  - `MONGO_INITDB_ROOT_PASSWORD`
  - `MONGO_PASS`
- Ajuste `TZ` (ex.: `America/Sao_Paulo`)
- Em Windows, `PUID`/`PGID` podem ser mantidos como `1000`

## Portas
- `8443/tcp`: interface web (HTTPS)
- `8080/tcp`: inform (adoção de dispositivos)
- `3478/udp`: STUN
- `10001/udp`: discovery
- Opcionais: `8843/tcp`, `8880/tcp`, `6789/tcp`, `5514/udp`, `1900/udp`

## Banco de dados
- Usa `mongo:7.0.15` com volume `./data:/data/db`
- O script `init-mongo.sh` cria o usuário `unifi` com permissões nas bases `unifi`, `unifi_stat` e `unifi_audit`
- Observação: o script de init roda apenas na primeira inicialização do Mongo (diretório `data` vazio). Se já houver dados, será necessário criar o usuário manualmente ou limpar o volume.

## Adoção de dispositivos
- Em Settings > System > Advanced, configure `Inform Host` com o IP do host que roda o controller (mantendo `8080:8080`)
- Para adoção manual via SSH em um AP:
  - `set-inform http://SEU_IP:8080/inform`

## Atualizações
- Em atualizações do Mongo, evite `latest` e fixe versões compatíveis
- Faça backup pelo UI do Unifi antes de upgrades maiores e restaure após

## Troubleshooting
- Porta 8443 indisponível:
  - Verifique firewall ou outros serviços ocupando a porta
  - `Test-NetConnection -ComputerName localhost -Port 8443` (Windows)
- Erro de Mongo/usuário:
  - Confira logs de `unifi-db` e se o usuário `unifi` existe
  - Recrie com `init-mongo.sh` (primeira inicialização) ou crie manualmente

## Licenças e créditos
- Imagem: LinuxServer.io
- Software: Ubiquiti Unifi Network Application
