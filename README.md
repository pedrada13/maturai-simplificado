# 🌱 MaturAI

**Guia de instalação e teste | Windows, Linux e macOS 26/27**

O **MaturAI** é um protótipo de visão computacional para acompanhar imagens de produtos hortifrúti. Um celular pode transmitir vídeo como câmera; o computador executa o **hub** em Python, processa imagens com um modelo YOLO e exibe vídeo e detecções no navegador.

> **Para a avaliação do Senac:** este guia prepara o ambiente e explica como iniciar o protótipo. O funcionamento da classificação depende de um **arquivo de modelo treinado**; instalar as bibliotecas, por si só, não cria um classificador de maturação. Os procedimentos são orientações de instalação, não uma garantia de testes já realizados em todos os sistemas.

## 1. O que é necessário?

- Computador com **Windows 10/11**, **Linux** ou **macOS 26/27** e conexão à internet para a instalação.
- **Python 3.12 ou 3.13 (recomendado para este projeto)**, com `pip`. A versão mais nova disponível no [site oficial do Python](https://www.python.org/downloads/) também pode ser instalada, mas bibliotecas de IA podem demorar a oferecer compatibilidade completa. Não é obrigatório usar a versão mais recente.
- Navegador atualizado (Chrome, Edge ou Safari); para transmitir, um celular com câmera.
- Arquivos `hub.py`, `camera.html` e `viewer.html` na **mesma pasta**.
- Um arquivo de pesos YOLO **`.pt` ou `.onnx` compatível**, por exemplo dentro de `models/`. O nome e caminho reais devem ser conferidos no projeto.
- Para abrir a câmera em outro aparelho: **Tailscale** nos dois dispositivos, acesso à mesma rede privada (tailnet) e **certificado HTTPS válido** para o computador que executa o hub.

**Bibliotecas usadas pelo `hub.py`:** `numpy`, `opencv-python` (importado como `cv2`), `aiohttp`, `aiortc`, `av` e `ultralytics` (YOLO). `torch` é instalado como dependência do Ultralytics; `onnxruntime` é opcional para modelos ONNX. Os demais imports do hub, como `asyncio`, `ssl`, `json` e `pathlib`, já vêm com o Python. Os arquivos HTML não precisam de instalação de pacotes Python.

## 2. Baixar os arquivos do MaturAI

1. Acesse **[Repositório do MaturAI no GitHub](https://github.com/pedrada13/maturai)**.
2. Clique em **Code → Download ZIP**.
3. Extraia o ZIP em uma pasta fácil de encontrar, como `Documentos/maturai`.
4. Abra um terminal **dentro da pasta que contém `hub.py`**. No Windows, abra a pasta pelo Explorador de Arquivos, clique na barra de endereço, digite `powershell` e pressione Enter. No macOS/Linux, abra o Terminal na pasta ou use `cd` até ela.

**Importante:** não copie um ambiente `venv` de outro computador. Crie um ambiente novo conforme as instruções abaixo.

## 3. Instalar o Python

### Windows

1. Acesse [python.org/downloads](https://www.python.org/downloads/) e procure a versão estável **3.13.x ou 3.12.x** para Windows. Use o instalador oficial ou o gerenciador de instalação do Python.
2. Se o instalador tradicional mostrar a opção **Add python.exe to PATH**, marque-a; conclua a instalação.
3. Abra um **novo PowerShell** e confira:

```powershell
py --version
```

Se o comando `py` não existir, tente `python --version`. Se houver várias versões instaladas, os exemplos abaixo usam `py -3.13` (substitua por `py -3.12` se essa foi a versão escolhida).

### Linux (Ubuntu, Debian e derivados)

Abra o Terminal e execute:

```bash
sudo apt update
sudo apt install -y python3 python3-pip python3-venv git
python3 --version
```

Se o sistema já oferecer Python 3.12 ou 3.13, pode usá-lo. Em outras distribuições, instale Python e o módulo `venv` pelo gerenciador de pacotes correspondente. **Não substitua à força o Python do sistema operacional.**

### macOS 26 ou 27 (Apple Silicon ou Intel)

1. Acesse [python.org/downloads/macos](https://www.python.org/downloads/macos/) e baixe o instalador `.pkg` da versão estável **3.13.x ou 3.12.x** compatível com seu Mac.
2. Abra o instalador e siga as telas.
3. Abra um novo Terminal e confira:

```bash
python3 --version
```

Para os comandos seguintes, prefira `python3.13` ou `python3.12`, conforme a versão instalada. Não é necessário instalar Xcode para começar, caso as bibliotecas tenham pacotes prontos para seu Mac.

## 4. Criar o ambiente e instalar as bibliotecas

O ambiente virtual (`.venv`) mantém as bibliotecas do MaturAI separadas dos demais programas. **Execute os comandos na pasta do projeto.**

### Windows (PowerShell)

Se você instalou o Python 3.13:

```powershell
py -3.13 -m venv .venv
.\.venv\Scripts\python.exe -m pip install --upgrade pip
.\.venv\Scripts\python.exe -m pip install numpy opencv-python aiohttp aiortc av ultralytics
```

Se instalou o **3.12**, troque apenas `py -3.13` por `py -3.12` na primeira linha. Os comandos usam o Python do ambiente diretamente, então **não precisam de ativação** nem de alterar a política de execução do PowerShell.

### Linux (Terminal)

```bash
python3 -m venv .venv
./.venv/bin/python -m pip install --upgrade pip
./.venv/bin/python -m pip install numpy opencv-python aiohttp aiortc av ultralytics
```

Se seu Linux tiver várias versões, use `python3.13 -m venv .venv` ou `python3.12 -m venv .venv` na primeira linha. Se aparecer `ensurepip is not available`, instale o pacote `python3-venv` correspondente à versão do Python.

### macOS 26/27 (Terminal)

```bash
python3.13 -m venv .venv
./.venv/bin/python -m pip install --upgrade pip
./.venv/bin/python -m pip install numpy opencv-python aiohttp aiortc av ultralytics
```

Se instalou Python **3.12**, substitua `python3.13` por `python3.12` na primeira linha.

**A instalação pode levar alguns minutos**, principalmente por causa do PyTorch, que é uma dependência do Ultralytics. Para começar, a execução pela **CPU** é a opção mais simples e funciona sem configuração de CUDA. Se quiser configurar aceleração NVIDIA depois, consulte [as instruções oficiais do PyTorch](https://pytorch.org/get-started/locally/).

### Testar se a instalação deu certo

**Windows:**

```powershell
.\.venv\Scripts\python.exe -c "import cv2, numpy, aiohttp, aiortc, av, ultralytics, torch; print('Bibliotecas instaladas com sucesso!')"
```

**Linux/macOS:**

```bash
./.venv/bin/python -c "import cv2, numpy, aiohttp, aiortc, av, ultralytics, torch; print('Bibliotecas instaladas com sucesso!')"
```

Se aparecer **`Bibliotecas instaladas com sucesso!`**, os imports principais funcionaram.

**Opcional, somente para modelos ONNX:** instale `onnxruntime` com o mesmo padrão de comando (`.\.venv\Scripts\python.exe -m pip install onnxruntime` no Windows ou `./.venv/bin/python -m pip install onnxruntime` no Linux/macOS). O uso de ONNX também depende da compatibilidade do modelo com o Ultralytics.

## 5. Preparar o HTTPS para a câmera do celular

O `hub.py` **não inicia sem certificado e chave TLS**. Para testes entre dispositivos, a opção recomendada é o [Tailscale](https://tailscale.com/download).

1. Instale o Tailscale no computador e no celular e conecte ambos à **mesma tailnet**, com acesso autorizado.
2. No [painel DNS do Tailscale](https://login.tailscale.com/admin/dns), habilite **MagicDNS** e **HTTPS Certificates** (é preciso permissão administrativa).
3. Descubra o **nome DNS completo do computador**, que termina em `.ts.net`, no aplicativo ou painel do Tailscale.
4. Abra um terminal **na pasta do MaturAI** e gere o certificado, substituindo o exemplo pelo nome real do seu computador:

**Windows (PowerShell):**

```powershell
tailscale cert nome-do-computador.sua-tailnet.ts.net
```

**Linux/macOS (Terminal):**

```bash
tailscale cert nome-do-computador.sua-tailnet.ts.net
```

No Linux, caso falte permissão, tente `sudo tailscale cert nome-do-computador.sua-tailnet.ts.net` e garanta que os arquivos resultantes sejam legíveis pelo usuário que inicia o hub.

Isso deve criar arquivos `.crt` e `.key` no diretório atual. **Não publique a chave `.key` no GitHub.** Se os arquivos tiverem nomes diferentes, passe-os explicitamente ao hub com `--cert` e `--key`.

> **Atenção:** um IP `100.x.y.z` do Tailscale **não corresponde ao nome do certificado HTTPS**. Para a câmera do navegador, use o endereço `https://nome-do-computador.sua-tailnet.ts.net:8443/camera` com o nome DNS que aparece no certificado. O uso de HTTPS é necessário para a API de câmera do navegador fora de `localhost`.

## 6. Iniciar o hub

Confirme antes:

- `hub.py`, `camera.html` e `viewer.html` estão lado a lado.
- Existe um modelo YOLO `.pt` ou `.onnx` que o projeto consegue carregar. **Substitua `models/SEU_MODELO.pt` pelo caminho real do arquivo.**
- O certificado `.crt` e a chave `.key` estão na pasta ou serão informados com `--cert` e `--key`.

**Windows (PowerShell):**

```powershell
.\.venv\Scripts\python.exe hub.py --model "models/SEU_MODELO.pt" --device cpu
```

**Linux/macOS:**

```bash
./.venv/bin/python hub.py --model "models/SEU_MODELO.pt" --device cpu
```

O hub usa, por padrão, a porta **8443**, recebe as câmeras por WebRTC e executa as detecções YOLO. Deixe o terminal aberto durante o teste. Para encerrar, pressione **Ctrl+C**.

Caso queira testar um comando pronto, fica mais ou menos assim, executado no exato diretório do projeto (que contém o arquivo best.pt, o modelo treinado):
python hub.py --model best.pt --device 0 --imgsz 640 --detect-fps 10 --fps 10 --delay-ms 150 --port 8443
explicação: o modelo é carregado na placa de vídeo disponível do sistema, com fallback automático para a CPU caso falhe. A inferência é feita em 640p (formato do treinamento do modelo, reconhece em resoluções maiores também), a 10 quadros por segundo e atraso intencional de 150 ms para evitar stutter.

Se não houver modelo treinado de maturação disponível, um modelo YOLO genérico compatível pode servir para **testar a infraestrutura**, mas **não comprova a classificação de frutas por maturação**.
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

## 7. Abrir o painel e transmitir uma câmera

1. **No computador:** abra `https://localhost:8443/viewer` se o certificado for aceito pelo navegador. Como o certificado Tailscale normalmente é emitido para o domínio `.ts.net`, o acesso recomendado é `https://nome-do-computador.sua-tailnet.ts.net:8443/viewer`.
2. **No celular:** conecte o Tailscale e abra `https://nome-do-computador.sua-tailnet.ts.net:8443/camera`.
3. Autorize o uso da câmera, escolha um ID simples, como `1`, e toque em **Transmitir**.
4. Volte ao **viewer**: a câmera deve aparecer na lista. Selecione-a para visualizar o vídeo e, se houver detecções, as caixas desenhadas sobre a imagem.
5. Se o vídeo não abrir em WebRTC, tente o botão **MJPEG** no viewer. Ele alterna entre os dois modos de transmissão.

**Teste mínimo bem-sucedido:** o terminal permanece sem erros fatais, `/api/status` responde, a câmera aparece como online, o vídeo é exibido no viewer e o modelo produz detecções quando reconhece objetos. O resultado específico depende dos pesos do modelo utilizado.

## 8. Problemas comuns

| Mensagem ou sintoma | O que fazer |
|---|---|
| `python` / `py` não reconhecido | Reabra o terminal e confirme a instalação do Python. No Windows, confira o PATH ou use o gerenciador oficial. |
| `No module named ...` | Repita a instalação **usando o Python de `.venv`**, conforme a seção 4. |
| `No matching distribution found` | Confirme que está usando Python 3.12/3.13, sistema 64 bits e `pip` atualizado. Algumas bibliotecas não têm pacotes para todas as combinações de versão e arquitetura. |
| `Certificado/chave nao encontrados` | Siga a seção 5 ou informe `--cert "caminho.crt" --key "caminho.key"` ao iniciar o hub. |
| Modelo não encontrado | Confira o caminho passado em `--model`. O argumento é obrigatório no código atual. |
| Câmera não abre / `getUserMedia` indisponível | Use HTTPS com domínio válido, permita acesso à câmera e confira o Tailscale. Não use `http://100.x.y.z` para a câmera. |
| Viewer vazio | Confirme que a câmera está transmitindo, que os dois dispositivos acessam o hub e que a porta 8443 não está bloqueada pelo firewall. |
| Instalação falha no Linux por `libGL.so.1` | Em Ubuntu/Debian, tente `sudo apt install -y libgl1`. |
| Mac Apple Silicon / Intel | Use o instalador Python correto para a arquitetura e crie o `.venv` no próprio Mac. |
| Inferência muito lenta | Comece com uma câmera, 540p e 5 FPS; CPU funciona, mas o desempenho depende do computador e do modelo. |

## 9. Informações técnicas e limitações do protótipo

- **Backend:** Python, `aiohttp`, `aiortc`, PyAV, OpenCV, NumPy e Ultralytics YOLO.
- **Frontend:** `camera.html` para captura e envio; `viewer.html` para visualizar vídeo e sobrepor detecções.
- **Protocolos:** HTTPS para a interface e sinalização, WebRTC para vídeo, com opção MJPEG no viewer.
- **Configuração inicial:** porta 8443, 5 FPS de saída, inferência configurável via `--detect-fps` e CPU por padrão.
- **Modelo:** obrigatório no `hub.py`; rótulos e capacidade de reconhecer estágios de maturação dependem do treinamento.
- **Estado atual:** este código mostra transmissão e detecções. Controle completo de estoque, alertas automáticos, rastreamento persistente e acionamento do Mesa Brasil **não devem ser considerados implementados apenas com esses três arquivos**.
- **Compatibilidade:** o guia inclui instruções para macOS 26/27, mas é necessário validar na máquina de destino, especialmente versões de PyTorch, PyAV e aiortc.

## Links úteis

- [Código-fonte do MaturAI](https://github.com/pedrada13/maturai)
- [Download oficial do Python](https://www.python.org/downloads/)
- [Ambientes virtuais Python](https://docs.python.org/pt-br/3/library/venv.html)
- [Instalação do Ultralytics](https://docs.ultralytics.com/pt/quickstart)
- [Instalação do PyTorch](https://pytorch.org/get-started/locally/)
- [Tailscale: instalar](https://tailscale.com/download)
- [Tailscale: certificados HTTPS](https://tailscale.com/docs/how-to/set-up-https-certificates)

---

**MaturAI | Protótipo educacional de visão computacional**  
Documentação preparada para facilitar a instalação e avaliação do projeto no Senac.
