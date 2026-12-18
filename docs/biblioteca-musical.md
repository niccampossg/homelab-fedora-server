# Biblioteca musical

## Preparar arquivos

Use arquivos de áudio que você tenha direito de armazenar. Antes de transferir, confira as tags com o MusicBrainz Picard ou ferramenta equivalente:

- Título da faixa
- Artista
- Artista do álbum
- Álbum
- Número da faixa
- Capa incorporada ou imagem ao lado das faixas

Uma estrutura por artista e álbum funciona bem:

```text
Artista/
└── Álbum/
    ├── 01 - Faixa.flac
    ├── 02 - Faixa.flac
    └── cover.jpg
```

O Navidrome também reconhece capas incorporadas e nomes comuns como `folder.jpg` e `front.jpg`.

## Transferir do computador para o servidor

Com `rsync`, substitua o caminho local e `x.x.x.x` pelos valores da sua instalação:

```bash
rsync -avh --partial --progress "$HOME/downloads-musica/" USUARIO@x.x.x.x:/srv/musicas/
```

Também é possível abrir a pasta remota pelo Arquivos do GNOME com SFTP:

```text
sftp://USUARIO@x.x.x.x/srv/musicas
```

## Playlists

O Navidrome importa playlists `.m3u` e `.m3u8` que ficam dentro da biblioteca musical. Os caminhos das faixas no arquivo de playlist devem ser relativos à raiz da biblioteca e usar `/` como separador.

Exemplo de entrada:

```text
#EXTM3U
Artista/Álbum/01 - Faixa.flac
Artista/Outro Álbum/03 - Outra Faixa.flac
```

## Atualizar a biblioteca

Depois de transferir faixas ou playlists, iniciar um Full Scan pelo painel do Navidrome. O scan indexa os arquivos e atualiza a biblioteca e as playlists importadas.
