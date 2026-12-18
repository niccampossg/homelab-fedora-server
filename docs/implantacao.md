# Implantação

Este guia descreve a estrutura usada pelo projeto. Ajuste diretórios e imagens conforme a instalação pretendida. Os arquivos `.container.example` são modelos Quadlet; remova o sufixo `.example` ao copiá-los para o diretório de unidades.

## Requisitos

- Fedora Server x86_64
- Podman com suporte a Quadlet e systemd
- Cockpit (opcional, para administração pelo navegador)
- Acesso aos registries das imagens dos serviços

## Preparar o host

Instale Podman e Cockpit e inicie o socket do Cockpit:

```bash
sudo dnf install -y podman cockpit
sudo systemctl enable --now cockpit.socket
```

Crie os diretórios persistentes:

```bash
sudo mkdir -p /srv/adguard/{conf,work}
sudo mkdir -p /srv/navidrome/data
sudo mkdir -p /srv/musicas
sudo mkdir -p /srv/uptimekuma/data
```

O AdGuard Home publica DNS na porta padrão 53. No Fedora, confirme que a porta está disponível no host antes de iniciar o container; o resolvedor local do sistema pode usar um listener nela.

## Instalar as unidades Quadlet

Na raiz deste repositório:

```bash
sudo install -D -m 0644 quadlet/adguard.container.example /etc/containers/systemd/adguard.container
sudo install -D -m 0644 quadlet/navidrome.container.example /etc/containers/systemd/navidrome.container
sudo install -D -m 0644 quadlet/uptimekuma.container.example /etc/containers/systemd/uptimekuma.container
sudo systemctl daemon-reload
sudo systemctl start adguard navidrome uptimekuma
```

Verifique as unidades:

```bash
sudo systemctl status adguard navidrome uptimekuma --no-pager
```

Os exemplos persistem a configuração em `/srv` e iniciam os serviços pelo systemd. O diretório `/srv/musicas` é montado como somente leitura dentro do Navidrome; transfira e organize os arquivos no host.

## Assistentes iniciais

Abra as interfaces no navegador usando o endereço local do host no lugar de `x.x.x.x`:

- AdGuard Home: `http://x.x.x.x:3000`
- Navidrome: `http://x.x.x.x:4533`
- Uptime Kuma: `http://x.x.x.x:3001`
- Cockpit: `https://x.x.x.x:9090`

Conclua a configuração inicial de cada serviço no respectivo assistente web.

No Uptime Kuma, podem ser monitorados os serviços AdGuard Home, Navidrome e Cockpit. Os canais de notificação são definidos na interface do Kuma.
