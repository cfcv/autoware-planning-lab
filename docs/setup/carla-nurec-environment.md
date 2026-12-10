# Run CARLA 1.0 on Slurm

This guide covers launching CARLA 1.0 offscreen on the `hperf` Slurm partition and verifying the server with an RGB camera capture. The setup was tested on Ubuntu 22.04.5 with an NVIDIA A100-SXM4-40GB and driver `580.126.09`.

The cluster uses Pyxis and Enroot to run SquashFS (`.sqsh`) images. The shared aiSim server image provides Vulkan userspace dependencies. Request the NVIDIA `graphics` driver capability when starting the container so the runtime exposes the host graphics libraries. A CARLA-specific image is a follow-up. [NVIDIA driver capabilities](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/latest/docker-specialized.html#driver-capabilities)

## Download and extract CARLA

Choose a directory on shared storage that the login node and compute nodes can access. The CARLA quick start lists a 225 GB disk requirement. The path below is the location used for this test. [CARLA binary quick start](https://carla-ue5.readthedocs.io/en/latest/start_quickstart/)

```bash
export CARLA_STORAGE=/data_zfs/user_data/$USER/carla
mkdir -p "$CARLA_STORAGE"
cd "$CARLA_STORAGE"

wget -c --progress=bar:force \
  'https://downloads.carlasim.com/Linux/CARLA_1.0.tar.gz'
tar -xzf CARLA_1.0.tar.gz
```

## Install the Python client

Run these commands from the login node. The archive includes wheels for multiple Python versions. Select the wheel whose `cp` tag matches the interpreter in your virtual environment. [CARLA client installation](https://carla-ue5.readthedocs.io/en/latest/start_quickstart/#install-client-library)

```bash
python3 -m venv "$CARLA_STORAGE/carla-env"
source "$CARLA_STORAGE/carla-env/bin/activate"

python_tag=$(python -c 'import sys; print(f"cp{sys.version_info.major}{sys.version_info.minor}")')
wheel_dir="$CARLA_STORAGE/Carla-1.0-Linux-Shipping/PythonAPI/carla/dist"
python -m pip install "$wheel_dir/carla-1.0-${python_tag}-${python_tag}-linux_x86_64.whl"
```

## Start the server

From the login node, request one GPU and open an interactive shell inside the shared aiSim container. Slurm selects the compute node.

```bash
NVIDIA_DRIVER_CAPABILITIES=compute,graphics,utility \
srun --partition=hperf --cpus-per-task=8 \
  --gres=gpu:1 \
  --container-image=/data_lustre/container_images/aisim_server+5.10.1.sqsh \
  --container-env=NVIDIA_DRIVER_CAPABILITIES \
  --no-container-entrypoint \
  --container-mounts="$CARLA_STORAGE:/work/carla" \
  --container-workdir=/work/carla/Carla-1.0-Linux-Shipping \
  --pty bash
```

Inside the container, note the hostname for the Python client. Check that `vulkaninfo` lists the allocated NVIDIA GPU as a physical device. On the tested node, it listed the A100 alongside the `llvmpipe` software device.

```bash
hostname
nvidia-smi --query-gpu=name,driver_version,memory.total --format=csv
vulkaninfo --summary
```

Start CARLA with a writable shader cache and leave this terminal open while testing the client. [CARLA offscreen rendering](https://carla-ue5.readthedocs.io/en/latest/core_rendering/#off-screen-rendering-mode)

```bash
export XDG_CACHE_HOME=/work/carla/.cache
mkdir -p "$XDG_CACHE_HOME"
./CarlaUnreal.sh -RenderOffScreen -quality-level=High -carla-rpc-port=2010
```

## Verify the server and RGB camera

In a second terminal on the login node, set `CARLA_STORAGE` to the same shared directory and activate the virtual environment. Replace `<compute-node>` with the hostname printed inside the allocation. If you changed the server's RPC port, use the same port in the client.

```bash
export CARLA_STORAGE=/data_zfs/user_data/sd43648/carla
source "$CARLA_STORAGE/carla-env/bin/activate"
cd "$CARLA_STORAGE"
export CARLA_HOST='<compute-node>'

python - <<'PY'
import os
from queue import Queue

import carla

client = carla.Client(os.environ["CARLA_HOST"], 2010)
client.set_timeout(10.0)
world = client.get_world()
carla_map = world.get_map()
print(f"CARLA {client.get_server_version()} | {carla_map.name}", flush=True)

pose = carla_map.get_spawn_points()[0]
pose.location.z += 2.0
rgb = world.get_blueprint_library().find("sensor.camera.rgb")
rgb.set_attribute("image_size_x", "640")
rgb.set_attribute("image_size_y", "360")
rgb.set_attribute("enable_postprocess_effects", "true")

frames = Queue()
original_weather = world.get_weather()
try:
    world.set_weather(carla.WeatherParameters.ClearNoon)
    camera = world.spawn_actor(rgb, pose)
    try:
        camera.listen(frames.put)
        for _ in range(30):
            frames.get(timeout=20)
        frame = frames.get(timeout=20)
        frame.save_to_disk("carla-smoke-rgb.png")
        print(f"Saved frame {frame.frame} to carla-smoke-rgb.png")
    finally:
        camera.destroy()
finally:
    world.set_weather(original_weather)
PY
```

Open `carla-smoke-rgb.png` and check that it shows a rendered scene. During testing at `High`, the first frame was overexposed. The capture looked good after discarding the first 30 frames with post-processing enabled.

This setup verified an offscreen CARLA server and native RGB capture on the Slurm A100. The official CARLA–NuRec reference-scene run is tracked in [issue #5](https://github.com/cfcv/autoware-planning-lab/issues/5).
