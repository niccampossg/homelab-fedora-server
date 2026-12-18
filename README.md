# Servidor doméstico com Fedora Server

Documentação de um servidor doméstico construído sobre Fedora Server, Podman e Quadlet. O projeto reúne serviços leves para filtragem DNS, streaming de música, administração e monitoramento.

## Visão geral

```text
Dispositivos da rede
       |
       +--> AdGuard Home — resolução DNS e filtros de anúncios/rastreadores
       +--> Navidrome — biblioteca e streaming de música
       +--> Uptime Kuma — estado dos serviços e notificações

Administrador --> Cockpit — painel web do Fedora Server
```

Os containers são descritos como unidades Quadlet e gerenciados pelo systemd. Dados persistentes ficam em diretórios do host, separados dos containers.

## Componentes

| Componente | Função |
| --- | --- |
| Fedora Server | Sistema operacional do host |
| Podman | Execução dos containers |
| Quadlet + systemd | Definição e ciclo de vida dos containers |
| Cockpit | Administração e observação do host pelo navegador |
| AdGuard Home | DNS local com filtros de anúncios e rastreadores |
| Navidrome | Streaming da biblioteca musical, compatível com clientes Subsonic/OpenSubsonic |
| Uptime Kuma | Monitoramento de disponibilidade e notificações |

## Perfil de hardware usado

- PC compacto x86_64
- Intel Core i5-6500 e Intel HD Graphics 530
- 8 GB DDR3L
- Armazenamento SATA de 500 GB
- Rede Ethernet cabeada

## Ferramentas para administrar a biblioteca musical

- spotDL (opcional): localizar áudio e aplicar metadados a partir de links de referência; não exporta os downloads offline do Spotify.
- MusicBrainz Picard: editar tags e incorporar capas aos arquivos de áudio.
- Arquivos (GNOME) via SFTP ou `rsync`: transferir arquivos entre o computador e o servidor.
- Navidrome: indexar tags, capas incorporadas, imagens de capa na pasta e playlists `.m3u`/`.m3u8`.
- Subtracks, Tempus, Ultrasonic ou outro cliente compatível com Subsonic/OpenSubsonic.

## Organização da biblioteca

Uma estrutura simples e previsível facilita a navegação e a manutenção:

```text
/srv/musicas/
├── Artista/
│   └── Álbum/
│       ├── 01 - Faixa.flac
│       ├── 02 - Faixa.flac
│       └── cover.jpg
└── playlists/
    └── Nome da playlist.m3u8
```

O Navidrome organiza principalmente pelos metadados dos arquivos. Título, artista, álbum e número da faixa devem estar preenchidos. A capa pode estar incorporada no áudio ou salva ao lado das faixas como `cover.jpg`, `folder.jpg` ou `front.jpg`.

Playlists importadas devem apontar para os arquivos de áudio usando caminhos relativos à biblioteca musical.

## Endereços de exemplo

Substitua `x.x.x.x` pelo endereço local apropriado para a sua instalação.

| Interface | URL de exemplo |
| --- | --- |
| AdGuard Home | `http://x.x.x.x:3000` |
| Navidrome | `http://x.x.x.x:4533` |
| Uptime Kuma | `http://x.x.x.x:3001` |
| Cockpit | `https://x.x.x.x:9090` |

## Operação básica

Os serviços de container usados no projeto são `adguard`, `navidrome` e `uptimekuma`.

```bash
# Conferir o estado dos serviços
sudo systemctl status adguard navidrome uptimekuma --no-pager

# Reiniciar um serviço
sudo systemctl restart navidrome

# Acompanhar o log de um serviço
sudo journalctl -u navidrome -f

# Ver uso atual dos containers
sudo podman stats --no-stream
```

O Uptime Kuma pode monitorar as interfaces dos serviços e enviar notificações pelo provedor configurado na própria instalação.

## Estrutura de dados usada

```text
/srv/adguard/conf       Configuração do AdGuard Home
/srv/adguard/work       Dados de trabalho do AdGuard Home
/srv/navidrome/data     Banco de dados e estado do Navidrome
/srv/musicas            Biblioteca de áudio
/srv/uptimekuma/data    Banco de dados e estado do Uptime Kuma
```

Os diretórios de dados são persistentes no host; recriar um container não deve ser tratado como método de apagar a biblioteca ou o estado do serviço.

## Publicar no GitHub

Este diretório é a raiz do repositório. Os arquivos descrevem a arquitetura e a operação do projeto. Os exemplos Quadlet estão em `quadlet/`; o roteiro geral está em [`docs/implantacao.md`](docs/implantacao.md).

O `.gitignore` exclui bancos locais, logs, cache, downloads e mídia para manter o repositório pequeno e sem conteúdo da biblioteca.
