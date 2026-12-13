# ros2-depth-viz (PT-BR)

![Python](https://img.shields.io/badge/Python-3.8+-3776AB?style=for-the-badge&logo=python&logoColor=white)
![ROS 2](https://img.shields.io/badge/ROS_2-Humble%20%2B-22314C?style=for-the-badge&logo=ros&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)

Nó ROS 2 minimalista que transforma **imagens de profundidade float32 (32FC1)** — câmeras ZED, sensores de profundidade do Gazebo — em **streams RGB colorizadas** (colormap TURBO) que qualquer navegador ou dashboard web exibe via `web_video_server`.

**O problema que resolve:** o `web_video_server` não consegue codificar profundidade `32FC1` em MJPEG — o frame chega preto ou roxo no navegador. Este nó assina a profundidade float bruta, normaliza (perto = claro, longe = escuro, com clip no alcance do sensor) e republica uma imagem `rgb8` colorizada que transmite normalmente.

<p align="center">
  <img src="docs/zed_color.png" alt="Imagem RGB da ZED 2i" width="300">
  <img src="docs/zed_depth.png" alt="Profundidade colorizada pelo depth_viz" width="300">
</p>

<p align="center"><sub>RGB e profundidade (após conversão) de uma ZED 2i no robô de entregas Smart Camaro</sub></p>

<p align="center">
  <img src="docs/zed_on_camaro.jpg" alt="Câmera ZED 2i montada no robô de entregas autônomo Smart Camaro" width="440">
</p>
<p align="center"><sub>A ZED 2i a bordo do Smart Camaro — onde este nó roda</sub></p>

## Executar

```bash
# dependências: numpy, opencv (opcional, mas recomendado)
pip install numpy opencv-python-headless   # ou: apt install python3-numpy python3-opencv

python3 depth_viz_node.py
# ou, dentro de um pacote:
ros2 run <seu_pacote> depth_viz_node.py
```

Tópicos e alcance são constantes no topo do arquivo — edite conforme o seu setup:

| Constante | Padrão | Significado |
|---|---|---|
| `RAW_TOPIC` | `/zed/zed_node/rgb/image_raw/depth_image` | entrada (float depth) |
| `VIZ_TOPIC` | `/zed/zed_node/rgb/depth_image_viz` | saída colorizada (`rgb8`) |
| `NEAR_M` | `0.2` | clip próximo (m) |
| `FAR_M` | `20.0` | clip distante (m) |

Depois aponte o `web_video_server` (ou qualquer consumidor MJPEG) para o `VIZ_TOPIC`:

```bash
ros2 launch web_video_server web_video_server.launch.py
# navegador: http://localhost:8080/stream?topic=/zed/zed_node/rgb/depth_image_viz
```

> Desenvolvido para levar a profundidade da ZED 2i ao dashboard web do **Smart Camaro**, robô de entregas autônomo do [GIPAR/IFBA](https://github.com/GIPAR) ([GIPAR/noblecamaro](https://github.com/GIPAR/noblecamaro)).

## Licença

[MIT](LICENSE)
