# ros2-depth-viz

![Python](https://img.shields.io/badge/Python-3.8+-3776AB?style=for-the-badge&logo=python&logoColor=white)
![ROS 2](https://img.shields.io/badge/ROS_2-Humble%20%2B-22314C?style=for-the-badge&logo=ros&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)

A tiny ROS 2 node that turns **float32 depth images (32FC1)** — ZED cameras, Gazebo depth sensors — into **colorized RGB streams** (TURBO colormap) that any browser or web dashboard can display via `web_video_server`.

**The problem it solves:** `web_video_server` cannot encode `32FC1` depth into MJPEG — the frame reaches the browser black or purple. This node subscribes to the raw float depth, normalizes it (near = bright, far = dark, clipped to the sensor range) and republishes a colorized `rgb8` image that streams normally.

<p align="center">
  <img src="docs/zed_color.png" alt="RGB image from the ZED 2i" width="300">
  <img src="docs/zed_depth.png" alt="Depth image colorized by depth_viz" width="300">
</p>

<p align="center"><sub>RGB and depth (after conversion) from a ZED 2i on the Smart Camaro delivery robot</sub></p>

<p align="center">
  <img src="docs/zed_on_camaro.jpg" alt="ZED 2i camera mounted on the Smart Camaro autonomous delivery robot" width="440">
</p>
<p align="center"><sub>The ZED 2i aboard the Smart Camaro — where this node runs</sub></p>

## How it works

```python
depth = np.frombuffer(data, dtype=np.float32).reshape((height, width))
norm  = 1.0 - (clipped - NEAR_M) / (FAR_M - NEAR_M)   # near → bright, far → dark
rgb   = cv2.applyColorMap((norm * 255).astype(np.uint8), cv2.COLORMAP_TURBO)
```

- Ignores non-`32FC1` messages (passes through only float depth)
- Handles `NaN`/`Inf` pixels gracefully
- Falls back to grayscale if OpenCV is unavailable (TURBO colormap when present)

## Run

```bash
# deps: numpy, opencv (optional but recommended)
pip install numpy opencv-python-headless   # or apt install python3-numpy python3-opencv

python3 depth_viz_node.py
# or, inside a package:
ros2 run <your_pkg> depth_viz_node.py
```

Topics and range are constants at the top of the file — edit to match your setup:

| Constant | Default | Meaning |
|---|---|---|
| `RAW_TOPIC` | `/zed/zed_node/rgb/image_raw/depth_image` | float depth input |
| `VIZ_TOPIC` | `/zed/zed_node/rgb/depth_image_viz` | colorized `rgb8` output |
| `NEAR_M` | `0.2` | clip near range (m) |
| `FAR_M` | `20.0` | clip far range (m) |

Then point `web_video_server` (or any MJPEG consumer) at `VIZ_TOPIC`:

```bash
ros2 launch web_video_server web_video_server.launch.py
# browser: http://localhost:8080/stream?topic=/zed/zed_node/rgb/depth_image_viz
```

> Developed to bring the ZED 2i depth feed into the web dashboard of **Smart Camaro**, the autonomous delivery robot of [GIPAR/IFBA](https://github.com/GIPAR) ([GIPAR/noblecamaro](https://github.com/GIPAR/noblecamaro)).

## License

[MIT](LICENSE)
