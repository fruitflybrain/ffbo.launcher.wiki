__NOTE__ This is based on documentation from https://github.com/nvidia/nvidia-container-runtime#docker-engine-setup

__NOTE__ nvidia-container-runtime can be set up automatically by executing the setup_gpu.sh script found in the main directory of this repository. This can be done using

```bash
sh setup_gpu.sh
```

First, we'll need to add the required repositories to apt-get. This can be done using (according to https://nvidia.github.io/nvidia-container-runtime/):

```bash
curl -s -L https://nvidia.github.io/nvidia-container-runtime/gpgkey | \
  sudo apt-key add -
distribution=$(. /etc/os-release;echo $ID$VERSION_ID)
curl -s -L https://nvidia.github.io/nvidia-container-runtime/$distribution/nvidia-container-runtime.list | \
  sudo tee /etc/apt/sources.list.d/nvidia-container-runtime.list
sudo apt-get update
```

After the repositories have been added, we can install nvidia-container-runtime using

```bash
sudo apt-get install nvidia-container-runtime
```

Now that we've installed the runtime, we can add it to docker and set it as the default runtime using

```bash
sudo tee /etc/docker/daemon.json <<EOF
{
    "runtimes": {
        "nvidia": {
            "path": "/usr/bin/nvidia-container-runtime",
            "runtimeArgs": []
        }
    },
    "default-runtime": "nvidia"
}
EOF
```


Then, restart your host's Docker daemon using

```bash
sudo pkill -SIGHUP dockerd
```