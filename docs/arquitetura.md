# Arquitetura

## Camadas

1. **Host:** Fedora Server em um computador x86_64 compacto, conectado à rede por Ethernet.
2. **Administração do host:** Cockpit e systemd.
3. **Containers:** Podman, com definições Quadlet em `/etc/containers/systemd/`.
4. **Serviços:** AdGuard Home, Navidrome e Uptime Kuma.
5. **Dados persistentes:** diretórios sob `/srv/`, montados nos containers.

## Responsabilidade dos serviços

- **AdGuard Home:** atende consultas DNS e aplica listas de filtragem. Sua configuração e dados de trabalho ficam separados em diretórios persistentes.
- **Navidrome:** indexa a biblioteca de áudio e serve música a clientes compatíveis com Subsonic/OpenSubsonic.
- **Uptime Kuma:** verifica periodicamente a disponibilidade dos serviços e mantém histórico de estado.
- **Cockpit:** apresenta informações e controles administrativos do Fedora Server.

## Persistência

Os dados que precisam sobreviver à recriação dos containers são mantidos no host:

```text
/srv/adguard/conf
/srv/adguard/work
/srv/navidrome/data
/srv/musicas
/srv/uptimekuma/data
```

O container do Navidrome recebe a biblioteca musical para leitura. A administração dos arquivos é feita no host, por SFTP ou transferência de arquivos.

## Modelo de inicialização

Cada container é descrito por um arquivo Quadlet (`.container`). O gerador do Podman cria uma unidade systemd correspondente; o systemd administra o início, parada, reinício e inicialização no boot.
