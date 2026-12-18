# Serviços

## AdGuard Home

Fornece a resolução DNS local e filtros de anúncios/rastreadores. A configuração persistente fica em `/srv/adguard/conf`, e os dados de trabalho em `/srv/adguard/work`.

Listas de filtragem usadas como base nesta instalação:

- AdGuard DNS Filter
- HaGeZi Multi Pro++
- HaGeZi Threat Intelligence Feeds (TIF)
- AdGuard Tracking Protection

A interface administrativa é acessada pelo endereço local do servidor, substituindo o IP pelo valor da própria instalação: `http://x.x.x.x:3000`.

## Navidrome

Servidor de música pessoal compatível com clientes Subsonic/OpenSubsonic. O banco de dados e o estado do serviço ficam em `/srv/navidrome/data`; a coleção de áudio fica em `/srv/musicas` e é montada somente para leitura no container.

O scanner automático está configurado para verificar a biblioteca periodicamente. Também é possível iniciar um Quick Scan ou Full Scan pela interface web. A interface de exemplo é `http://x.x.x.x:4533`.

Clientes Android compatíveis usados/testados no projeto incluem Subtracks; Tempus, Ultrasonic e Wavio são alternativas.

## Uptime Kuma

Painel de monitoramento mantido em `/srv/uptimekuma/data`. Os monitores acompanham a disponibilidade do AdGuard Home, Navidrome e Cockpit. A imagem usada é a linha principal v2, não a antiga tag `latest` que permanecia na v1.

Interface de exemplo: `http://x.x.x.x:3001`.

## Cockpit

Painel web do Fedora Server, instalado no host. É usado para consultar estado, recursos, serviços e atualizações do sistema. Interface de exemplo: `https://x.x.x.x:9090`.
