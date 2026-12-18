# MaturAI WebRTC Hub

Novo motor, sem reaproveitar o código de referência: celulares publicam vídeo WebRTC; o hub decodifica uma única vez, mantém buffer temporal e entrega uma trilha com cadência fixa aos viewers.

## Arch Linux

```bash
sudo pacman -S --needed python python-pip ffmpeg opencv
python -m venv .venv
source .venv/bin/activate
python -m pip install -U pip
python -m pip install -r requirements.txt
```

Se `aiortc` e `aiohttp` já estiverem no mesmo ambiente, instale apenas o restante:

```bash
python -m pip install av opencv-python-headless numpy
```

## Certificado Tailscale

Na pasta destes arquivos, os nomes das chaves são `sua-tailnet.ts.net.crt` e `sua-tailnet.ts.net.key`. (um certificado, uma chave)

```bash
sudo tailscale cert --cert-file sua-tailnet.ts.net.crt --key-file sua-tailnet.ts.net.key sua-tailnet.ts.net
sudo chown "$USER":"$USER" sua-tailnet.ts.net.{crt,key}
chmod 600 sua-tailnet.ts.net.key
```

## Executar

```bash
source .venv/bin/activate
python hub.py --port 8443 --fps 5 --delay-ms 400 \
  --cert sua-tailnet.ts.net.crt \
  --key sua-tailnet.ts.net.key
```

Acesse:
- câmera: `https://sua-tailnet.ts.net:8443/camera`
- painel: `https://sua-tailnet.ts.net:8443/viewer`
- câmera isolada: `https://sua-tailnet.ts.net:8443/viewer?cam=1`
- frame BGR/JPEG para teste de YOLO: `/api/frame/1`

## Integração YOLO

`CameraBuffer.choose()` devolve o frame já estabilizado pelo atraso. Para inferência, converta com `frame.to_ndarray(format="bgr24")`. Rode a inferência em worker separado e guarde a imagem anotada em outro campo, sem bloquear `ingest()` nem o event loop. No notebook i7-6500U, use um worker e rodízio entre câmeras.

## Ajustes

- Menor atraso: `--delay-ms 300`
- Mais estabilidade em rede variável: `--delay-ms 500`
- Baixo custo sugerido: `--fps 5`
- A captura tenta 720p e 10 a 15 fps; o hub entrega 5 fps estáveis por padrão.


## Controles adicionados

- `/camera`: botão **FPS/Bitrate** controla o FPS de captura WebRTC e o `maxBitrate` do encoder do navegador.
- `/viewer`: botão **FPS/Bitrate** controla o FPS exibido no MJPEG e o bitrate aproximado do stream HTTPS.
- Opções de FPS: 5, 12, 24 e 30.
- Bitrate: 500 Kbps a 20 Mbps.

Observação: o viewer usa MJPEG, então o bitrate é um alvo aproximado por qualidade JPEG. A transmissão do celular para o hub continua sendo vídeo WebRTC.
