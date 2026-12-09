# Mídia

Anotações gerais sobre Mídia: programas e configurações.

## `exiftool`

Programas necessários:

```sh
[sudo] apt install libimage-exiftool-perl
```

Extrair o valor *raw* de um metadado:

```sh
exiftool -t -S -<metadata> file.txt
```

## `ffmpeg`

*Parâmetros usados:*

- `<speed>`: Pode variar de `0` até `1`, sendo que 1 é a velocidade normal, logo, **0.75** é **25%** mais rápido, **0.5** é **50%** e assim sucessivamente

Programas necessários:

```sh
[sudo] apt install ffmpeg
```

Aumentar a velocidade de um vídeo:

```sh
ffmpeg -i /path/video.mp4 -filter:v "setpts=<speed>*PTS" -an /path/output.mp4
```

*LINKS:*

- [Blog Viva o Linux](<https://www.vivaolinux.com.br/dica/Como-aumentar-ou-reduzir-a-velocidade-de-um-video-via-linha-de-comando>)

*MKV to MP4:*

```sh
ffmpeg -i /path/video.mkv -codec copy /path/video.mp4
```

*VIDEO to GIF:*

```sh
ffmpeg -i /path/video.mp4 /path/image.gif
```

## `ffprobe`

*Parâmetros usados:*

- `<path>`: Caminho para arquivo no sistema

Programas necessários:

```sh
[sudo] apt install ffmpeg
```

Saber a resolução atual do vídeo e seus multiplicadores:

```sh
vid='<path>' # change this to the path of your video
xes='2 3 4 5 6 7 8'
res="$(ffprobe -v error -select_streams v:0 -show_entries stream=width,height -of csv=s=x:p=0 "$vid")"
w="${res%x*}"; h="${res#*x}"

echo "res x1: $res"
for x in $xes; do
    bc <<< "print \"res x$x: \", $w*$x, \"x\", $h*$x, \"\n\""
done
```

## `imgp`

Nomenclatura de `HxV`:

- *Horizontal x Vertical*
- *X Axis x Y Axis*
- *Width x Height*

*Parâmetros usados:*

- `<resolution>`: Representação de resolução em `HxV` ou `%`
- `<quality>`: Valor da `%` de qualidade da imagem

*Opções usadas:*

- `-w`: Sobrescreve a imagem original
- `-r`: Aplica recursividade
- `-n`: Permite a imagem ser escala para dimensões maiores que 100%
- `-x <resolution>`: Adapta a imagem para a resolução especificada
- `-q <quality>`: Especifica a qualidade final da imagem (para imagens JPEG)

Programas necessários:

```sh
[sudo] apt install imgp
```

Adapta a imagem para a resolução preservando a altura:

```sh
imgp [-w] -rnx 1366x768 -q 95 /path/folder/ image.png
```

Adapta a imagem apenas na largura e especifica a alatura:

```sh
imgp [-w] -rnx 0x250 -q 95 /path/folder/ image.png
```

Escala a imagem para 150%:

```sh
imgp [-w] -rnx 150 -q 95 /path/folder/ image.png
```

## `tiv`

Programas necessários:

```sh
[sudo] apt install tiv
```

Ver imagens pelo terminal:

```sh
tiv /path/image.png
```

## `gifwrap`

Programas necessários:

```sh
[sudo] apt install gifwrap
```

Ver *gifs* pelo terminal:

```sh
gifwrap -f /path/image.gif
```

*OBSERVAÇÕES:*

- Deixe o menor *zoom* possível do terminal

## `gocr`

Programas necessários:

```sh
[sudo] apt install gocr
```

Extrair textos de imagens:

```sh
gocr /path/image.png
```

## `yt-dlp`

Listar formatos disponíveis:

```sh
yt-dlp -F <url>
```

Baixar somente áudio:

```sh
yt-dlp -x --audio-format mp3 <url>
```

Baixar áuido e vídeo, específicando tipo e resolução do vídeo (pode-se específicar somente o tipo ou resolução):

```sh
yt-dlp -S ext:mp4,res:1080 <url>
```

Baixar áudio e vídeo na melhor qualidade em conjunto, ou seja, a melhor qualidade de vídeo que tenha seu áuido diretamente compatível:

```sh
yt-dlp -f mp4 <url>
```

## `spotdl`

Ferramenta para *downalod* de mídia via URLs de Spotify e YouTube.

As dependências `ffmpeg` e `deno` são instaladas localmente na *home* do usuário (ou na pasta onde a ferramenta executa), então é seguro aceitar o *overwrite* (se solicitado).

Caso esteja utilizando a ferramenta de duas formas/versões diferentes, teoricamente basta fazer o *download* sempre que começar a utilizar para que a ferramenta atual baixe suas dependências compatíveis.

### Instalação

Instalação via Python:

1. Instale o Python no sistema:
	```sh
	[sudo] apt install python3-venv python3-full
	```
1. Crie e entre numa pasta destinada:
	```sh
	mkdir -v music/ && cd music/
	```
1. Crie o ambiente Python virtual:
	```sh
	python3 -m venv .venv
	```
1. Ative o ambiente virtual:
	```sh
	source .venv/bin/activate
	```
1. Instale o `spotdl`:
	```sh
	python -m pip install spotdl
	```
1. Se o `ffmpeg` ainda não estiver instalado no sistema e quiser instala-lo no ambiente virtual:
	```sh
	spotdl --download-ffmpeg
	```
1. Se o `deno` ainda não estiver instalado no sistema e quiser instala-lo no ambiente virtual:
	```sh
	spotdl --download-deno
	```

"Instalação" via executável:

1. Baixe a última versão do binário na [*página de releases*](https://github.com/spotDL/spotify-downloader/releases/latest)
1. Se a pasta temporária do seu sistema tiver restrições execução, execute o binário em outro pasta passando a variável de ambiente `TMPDIR`:
	```sh
	TMPDIR="$PWD" ./spotdl
	```
1. Instale as dependências da ferramenta:
	```sh
	[TMPDIR="$PWD"] ./spotdl --download-ffmpeg
	```
	```sh
	[TMPDIR="$PWD"] ./spotdl --download-deno
	```
1. Especifique o caminho da instalação das dependências na utilização (se houver conflito com a biblioteca já instalada no sistema):
	```sh
	[TMPDIR="$PWD"] ./spotdl [--ffmpeg ~/.config/spotdl/ffmpeg] '<url>'
	```

### Utilização

Para baixar música, álbum ou artista, passe a URL do Spotify:

```sh
spotdl '<url>' [--output '{artist}/{album}/{title}.{output-ext}']
```

Caso muitos *downloads* estejam falhando (provavelmente por limite de requisições), tente usar um *proxy*:

1. Serve um servidor *proxy* Tor local:
	```sh
	docker run --rm -it -p 127.0.0.1:3128:3128 [-e "TOR_INSTANCES=40"] [-e "TOR_REBUILD_INTERVAL=3600"] zhaowde/rotating-tor-http-proxy
	```
1. Passe as opções para o comando:
	```sh
	spotdl download '<url>' --proxy http://127.0.0.1:3128 --threads 10
	```

Especificar opções para o *download* das músicas passado diretamente para o `yt-dlp`:

```sh
spotdl --yt-dlp-args '--sleep-requests 1 --sleep-interval 5 --max-sleep-interval 10 --retry-sleep exp=2:32'
```

Informar credenciais YouTube caso esteja tomando erro de *download* em músicas privadas ou protegidas:

1. Instale a extensão de navegador para capturar *cookies* no estilo Netscape no [Chrome](https://chrome.google.com/webstore/detail/get-cookiestxt-locally/cclelndahbckbenkjhflpdbgdldlbecc) ou [Firefox](https://addons.mozilla.org/en-US/firefox/addon/cookies-txt/)
1. Faça o [*login*](https://www.youtube.com/) na sua conta do YouTube
1. Use a extensão para salvar o *cookie file*
1. Passe o *cookie* via opções:
    ```sh
    spotdl --cookie-file cookies.txt
    ```

Passar credenciais Spotify caso esteja tomando limite de requisição na hora de buscar informações ou o servidor de credenciais *default* não esteja disponível:

1. Faça o [*login*](https://accounts.spotify.com/login) na sua conta do Spotify
1. Acesse o [painel do desenvolvedor](https://developer.spotify.com/dashboard) do Spotify
1. Crie um novo aplicativo e coloque as informações obrigatórias ("*Redirect URIs*", pode informar uma URI *fake* como `http://127.0.0.1:3000`)
1. Acesse o aplicativo criado
1. Pegue o "Client ID" e o "Client secret"
1. Gere o *token* de autenticação:
    ```sh
    curl -X POST "https://accounts.spotify.com/api/token" -H "Content-Type: application/x-www-form-urlencoded" -d "grant_type=client_credentials&client_id=<id>&client_secret=<secret>"
    ```
1. Teste o *token* de autenticação:
    ```sh
    curl -L 'https://api.spotify.com/v1/artists/6MQhMvMTFK4nAQzoOKrwY3' -H 'Authorization: Bearer <token>'
    ```
1. Passe as credenciais via opções:
    ```sh
    spotdl --client-id '<id>' --client-secret '<secret>' --auth-token '<token>'
    ```

Exemplo de utilização completa com credencial (sem *proxy*) em *loop*:

```sh
while read link; do spotdl download "$link" --output '{artist}/{album}/{title}.{output-ext}' --threads 3 --cookie-file cookies.txt --yt-dlp-args '--sleep-requests 1 --sleep-interval 5 --max-sleep-interval 10 --retry-sleep exp=2:32'; sleep 1m; done < links.txt
```

Exemplo de utilização completa com *proxy* (sem credencial) em *loop*:

```sh
while read link; do spotdl download "$link" --output '{artist}/{album}/{title}.{output-ext}' --proxy http://127.0.0.1:3128 --threads 10 --yt-dlp-args '--sleep-requests 1 --sleep-interval 3 --max-sleep-interval 10 --retry-sleep exp=2:32'; sleep 1m; done < links.txt
```

### Atualização

Para atualizar o `spotdl`:

```sh
python -m pip install -U spotdl
```

~Para atualizar a API do `spotdl`:~

```sh
python -m pip install -U spotapi
```

## `mkvtoolnix`

Programas necessários:

```sh
[sudo] apt install mkvtoolnix
```

Mesclar arquivos MP4 (depois é necessário converter de volta para MP4):

```sh
mkvmerge -o final.mp4 video_1.mp4 \+ video_2.mp4
```

## `pdftoppm`

Programas necessários:

```sh
[sudo] apt install poppler-utils
```

*PDF to IMAGE:*

```sh
# one to one
pdftoppm -png /path/file.pdf /path/file.pdf

# multiples, one to one
find /path/folder -maxdepth 1 -type f -name -name '*.pdf' -exec pdftoppm -png '{}' '{}' \;
```

## `avifenc`

*Parâmetros usados:*

- `<quality>`: Valor da qualidade final da imagem num *range* de `{0..100}`
- `<speed>`: Valor da velocidade de processamento num *range* de `{0..10}`
- `<jobs>`: Contagem de processadores a serem usados na condificação ou `all` para usar todos de forma automática
- `<procs>`: Contagem de processadores a serem usados na paralelização de processos

*Opções usadas:*

- `-q <quality>`: Qualidade da codificação, `0` **menor qualidade** e tamanho, `100` **maior qualidade** e tamanho (`50` **melhor custo benefício**)
- `-s <speed>`: Velocidade da condificação, `0` **melhor compressão** lento, `10` **pior compressão** rápido (`5` melhor **custo benefício**)
- `-j <jobs>`: Quantidade de processadores usados para processamento simultâneo (paralelismo)

Programas necessários:

```sh
[sudo] apt install libavif-bin
```

Converter JPG|JPEG|PNG|Y4M para AVIF:

```sh
avifenc [-q <quality>] [-s <speed>] [-j <jobs>] /path/image.png /path/image.avif
```

Converter múltiplos em paralelo:

```sh
find /path/images -not -path '*/images' | parallel -j<procs> 'avifenc -q <quality> -s <speed> -j <jobs> {} {.}.avif'
```

## `rav1e`

*Parâmetros usados:*

- `<path>`: Caminho para arquivo no sistema
- `<quantizer>`: Valor da qualidade final do vídeo num *range* de `{0..255}`
- `<speed>`: Valor da velocidade de processamento num *range* de `{0..10}`
- `<threads>`: Contagem de processadores a serem usados na condificação
- `<tiles>`: Contagem de quadros a serem processados por vez de cada *frame*
- `<jobs>`: Contagem de processadores a serem usados na paralelização de processos

*Opções usadas:*

- `-i <path>`: Caminho do vídeo de entrada (de qualquer tipo que o `ffmpeg` suporte)
- `-qp <quantizer>`: Qualidade da codificação, `0` **maior qualidade** e tamanho, `255` **menor qualidade** e tamanho (`128` **melhor custo benefício**)
- `-speed <speed>`: Velocidade da condificação, `0` **melhor compressão** lento, `10` **pior compressão** rápido (`5` melhor **custo benefício**)
- `-threads <threads>`: Quantidade de processadores usados para processamento simultâneo (paralelismo)
- `-tiles <tiles>`: Quantidade de quadros de *frame* processados simultâneamente (paralelismo)

Programas necessários:

```sh
[sudo] apt install librav1e-dev ffmpeg
```

Encodar MP4|MKV|MOV|AVI|WebM em AV1:

```sh
ffmpeg -i /path/video.mp4 -c:v librav1e [-qp <quantizer>] [-speed <speed>] [-threads <threads>] [-tiles <tiles>] /path/video.mkv
```

Encodar múltiplos em paralelo:

```sh
find /path/videos -not -path '*/videos' | parallel -j<jobs> 'ffmpeg -i {} -c:v librav1e -qp <quantizer> -speed <speed> -threads <threads> -tiles <tiles> {.}.mkv'
```

*OBSERVAÇÕES:*

- Para um bom equilíbrio de paralelismo em um processamento individual de vídeo, utilize um proporção de 50% até 75% de *tiles* em relação a quantidade de *threads* (*e.g.* `-threads 12 -tiles 6`, `-threads 12 -tiles -9`)

## *Video2X*

*Parâmetros usados:*

- `<scale>`: Escala multiplicada automaticamente (para duplicar a resolução (x2), `2`, para quadruplicar (x4) `4`)
- `<width>`: Largura da resolução (em *pixels*)
- `<heigth>`: Altura da resolução (em *pixels*)

Fazer *upscaling* em vídeo via RealESRGAN:

```sh
video2x -i input.mp4 -o output.mp4 -p realesrgan -s <scale> --realesrgan-model realesr-animevideov3
```

Fazer *upscaling* em vídeo via `libplacebo` & Anime4Kv4 Mode A+A:

```sh
video2x -i input.mp4 -o output.mp4 -w <width> -h <height> -p libplacebo --libplacebo-shader anime4k-v4-a+a
```

*LINKS:*

- [Homepage](https://github.com/k4yt3x/video2x)
- [Documentation](https://docs.video2x.org/index.html)

## *ImageMagick*

Programas necessários:

```sh
[sudo] apt install imagemagick
```

### `identify`

Verificar metadados de imagens:

```sh
identify -verbose /path/image.png | grep exif
```

### `mogrify`

Remover metadados de imagens:

```sh
mogrify -strip /path/folder/*.png
```

*IMAGE to PDF:*

```sh
# one to one
mogrify -format pdf /path/image.png

# multiples, one to one
mogrify -format pdf /path/folder/*.png
```

### `convert`

*IMAGE to PDF:*

```sh
# one to one
convert /path/image.png /path/document.pdf

# many to one
convert /path/folder/*.png /path/document.pdf

# multiples, one to one
for file in /path/folder/*.png; do convert "$file" "${file%.*}.pdf"; done
```

### *Troubleshooting*

Se houver erro de não permissão devido a policitas para PDFs:

```sh
sed -Ei 's,(<policy domain="coder" rights=").*(" pattern="PDF" />),\1read|write\2,' /etc/ImageMagick-?/policy.xml
```

## SVG

Programas necessários:

```sh
[sudo] apt install librsvg2-bin imagemagick
```

*SVG to PNG:*

```sh
rsvg-convert -o /path/image.png /path/image.svg
```

*SVG to JPG:*

```sh
# can set background color as desired
rsvg-convert -b '#ffffff' /path/image.svg | magick - /path/image.jpg
```

## Fonts

Configuração de fontes no sistema.

### Tipos

- `truetype` ou `ttf`
- `opentype` ou `otf`
- `webfonts` ou `woff`

Colocar as pastas de fontes dentro das pastas dos seus respectivos tipos, *e.g.* `<path>/truetype/Monospace`.

### Diretórios

- Nível de sistema:
	`/usr/share/fonts/<type>/<family>`
- Nível de usuário:
	`~/.local/share/fonts/<type>/<family>`

### Comandos

Comandos de fontes no Linux.

#### `fc-list`

Listar todas as fontes:

```sh
fc-list
```

Filtrar fontes no *userspace*:

```sh
fc-list | grep .local
```

#### `fc-match`

Checar com qual fonte casa a *string*:

```sh
fc-match <name>
```

*OBSERVAÇÕES:*

- As vezes será necessário passar o nome completo da fonte para que seja reconhecida
- Pode-se considerar que esse mesmo nome buscado no `fc-match`, o resultado é o mesmo quando definimos fontes em aplicativos

#### `fc-cache`

*Opções usadas:*

- `-f`: Força o escaneamento dos diretórios
- `-r`: Apaga o cache existente e escaneia
- `-s`: Faz o escaneamento somente dos diretórios do sistea

Atualizar o *cache* de fontes:

```sh
fc-cache [<options>]
```
