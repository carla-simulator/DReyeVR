# Installing Carla on Ubuntu 20.04+
This guide covers the Ubuntu-specific requirements for installing Carla 0.9.13 with DReyeVR. For the general installation steps, see [Install.md](Install.md).

## Prerequisites
- **Ubuntu 20.04 or newer**
- **130 GB disk space.** Carla will take around 31 GB and Unreal Engine will take around 91 GB so have about 130 GB free to account for both of these plus additional minor software installations.
- **An adequate GPU.** CARLA aims for realistic simulations, so the server needs at least a 6 GB GPU although 8 GB is recommended. A dedicated GPU is highly recommended for machine learning.
- **Two TCP ports and good internet connection.** 2000 and 2001 by default. Make sure that these ports are not blocked by firewalls or any other applications.
- **IMPORTANT: Proprietary drivers installed.** Please make sure that you are using the latest stable version of proprietary drivers (for instance, Nvidia). Check [this guide](https://linuxconfig.org/how-to-install-the-nvidia-drivers-on-ubuntu-20-04-focal-fossa-linux) for installing and updating the Nvidia driver on Ubuntu 20.04.

## Software requirements

### Clang compiler
The CARLA team originally uses clang-8 which is outdated and not available on Ubuntu 20.04+. We have tested successfully with **clang-14** (the default on Ubuntu 22.04)

```bash
sudo apt-get install build-essential clang lld g++-7 cmake ninja-build libvulkan1 python3-dev python3-pip libpng-dev libtiff5-dev libjpeg-dev tzdata sed curl unzip autoconf libtool rsync libxml2-dev git
```

### Python version
**IMPORTANT:** We highly recommend using **Python 3.7** for building the PythonAPI. Newer Python versions (3.8+) can cause issues when compiling Boost 1.72.0.

You can use [pyenv](https://github.com/pyenv/pyenv) to manage Python versions:
```bash
# Install pyenv (if not installed)
curl -fsSL https://pyenv.run | bash

# Install Python 3.7.9
pyenv install 3.7.9

# Set it as local version for the carla directory (run this inside the carla repo)
pyenv local 3.7.9
```

If using pyenv, you may need to create a symlink for the Python headers:
```bash
ln -s ~/.pyenv/versions/3.7.9/include/python3.7m ~/.pyenv/versions/3.7.9/include/python3.7
```

### Python dependencies
Version 20.3 or higher of **pip3** is required. To check if you have a suitable version, run:
```bash
pip3 -V
```
If you need to upgrade:
```bash
pip3 install --upgrade pip

# If using pyenv, you may need to specify the full path:
~/.pyenv/versions/3.7.9/bin/python3.7 -m pip install --upgrade pip
```

Install the required Python dependencies:
```bash
pip3 install --user -Iv setuptools==47.3.1
pip3 install --user distro
pip3 install --user wheel auditwheel
pip3 install nose2
```

## Troubleshooting

### Boost compilation fails with `pyconfig.h` not found
This usually happens when Python headers are not found. If using pyenv:
```bash
ln -s ~/.pyenv/versions/3.7.9/include/python3.7m ~/.pyenv/versions/3.7.9/include/python3.7
```

## Next Steps

Once you have installed the Ubuntu requirements, follow the general installation steps in [Install.md](Install.md).
