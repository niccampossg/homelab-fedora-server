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

## Obter e organizar arquivos com spotDL

O spotDL é uma ferramenta de código aberto que usa links do Spotify para identificar faixas e metadados, e procura o áudio no provedor configurado. **Não exporta os arquivos offline do Spotify Premium**, e o resultado não é garantidamente sem perdas: a qualidade depende da fonte encontrada. Use somente áudio que você tenha direito de armazenar.

### Preparação inicial

No Fedora do computador usado para organizar a biblioteca, crie um ambiente Python isolado e instale o spotDL:

```bash
python3 -m venv "$HOME/spotdl-env"
source "$HOME/spotdl-env/bin/activate"
python -m pip install --upgrade spotdl
spotdl --download-ffmpeg
spotdl --download-deno
mkdir -p "$HOME/downloads-musica"
```

`spotdl --download-ffmpeg` e `spotdl --download-deno` preparam dependências usadas pela ferramenta. Em novos terminais, ative novamente o ambiente com `source "$HOME/spotdl-env/bin/activate"`.

### Baixar um álbum

Copie o link do álbum no Spotify, entre na pasta local de downloads e rode:

```bash
cd "$HOME/downloads-musica"
spotdl download "https://open.spotify.com/album/ID_DO_ALBUM" \
  --audio youtube-music youtube \
  --threads 2 \
  --output "{artist}/{album}/{track-number} - {title}.{output-ext}"
```

Troque `ID_DO_ALBUM` pelo identificador do álbum. Deixe o link entre aspas. A estrutura de saída organiza as faixas por artista e álbum e inclui número e título da faixa no nome do arquivo.

### Baixar uma playlist do Navidrome

Para além dos arquivos de áudio, peça ao spotDL para criar um `.m3u8` com a ordem da playlist:

```bash
cd "$HOME/downloads-musica"
spotdl download "https://open.spotify.com/playlist/ID_DA_PLAYLIST" \
  --audio youtube-music youtube \
  --threads 2 \
  --output "{artist}/{album}/{track-number} - {title}.{output-ext}" \
  --m3u "{list}.m3u8"
```

O arquivo da playlist é criado na pasta de saída, com caminhos relativos às faixas. Envie tanto as pastas de áudio quanto o `.m3u8` para a raiz `/srv/musicas`; o Navidrome pode então importá-lo como playlist.

### Completar downloads incompletos

Examine a saída do spotDL para identificar faixas baixadas e faixas que falharam. Rode o mesmo comando novamente para tentar preencher ausências; por padrão, arquivos que já existem são ignorados. Se o serviço de origem pedir confirmação humana ou bloquear temporariamente as solicitações, pare e tente mais tarde em vez de repetir rapidamente.

Use o MusicBrainz Picard para conferir/corrigir tags e capas quando uma faixa não for identificada corretamente.

### Qualidade de áudio

O spotDL não transforma uma fonte com perdas em áudio sem perdas. A opção `--bitrate` controla a conversão de saída; uma taxa maior pode aumentar o arquivo sem recuperar qualidade que não existia na fonte. Para comparar opções de formato e bitrate, consulte `spotdl download --help` e a documentação do projeto spotDL.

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
