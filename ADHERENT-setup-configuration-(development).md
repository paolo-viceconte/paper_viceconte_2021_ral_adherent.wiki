This wiki provides instructions on how to configure a development environment for the ADHERENT framework. It exploits [docker](https://www.docker.com/), [docker-compose](https://docs.docker.com/compose/), [devenv](https://github.com/diegoferigo/devenv) and an adaptation of the tools provided in the [development-iit](https://github.com/diegoferigo/development-iit) repo. Please follow the steps below if you want to configure this setup from scratch. Then, follow the [ADHERENT scripts execution (development)](https://github.com/paolo-viceconte/paper_viceconte_2021_ral_adherent/wiki/ADHERENT-scripts-execution-(development)) to test the environment configuration and reproduce the results in the paper.

## 1. Install [`docker`](https://www.docker.com/)

Install `docker` by following the [Install Docker Engine on Ubuntu](https://docs.docker.com/engine/install/ubuntu/) guide ([Install using the repository](https://docs.docker.com/engine/install/ubuntu/#install-using-the-repository) is suggested as installation method). Make sure you follow also the post-installation steps in [Manage Docker as a non-root user](https://docs.docker.com/engine/install/linux-postinstall/#manage-docker-as-a-non-root-user) and verify that you can run `docker` commands without `sudo` by:
```bash
docker run hello-world
```

## 2. Install [`docker-compose`](https://docs.docker.com/compose/)

Install `docker-compose` by following the [Install Docker Compose](https://docs.docker.com/compose/install/) guide and test the installation by running:
```bash
docker-compose --version
```

## 3. Clone and install [`devenv`](https://github.com/diegoferigo/devenv)

```bash
mkdir ~/git && cd ~/git
git clone https://github.com/paolo-viceconte/devenv.git devenv_fork
cd devenv_fork
git checkout adherent_dev
pip install .
```

The `devenv` executable is installed in the `~/.local/bin` folder. In order to use it, the directory must be added to the `$PATH` environment variable, e.g. by modifying `~/.bashrc`:

```bash
nano ~/.bashrc 
```

Append:

```bash
[...]

# Extend system path
export PATH="~/.local/bin:$PATH"
```

Save and run:

```bash
source ~/.bashrc
```

## 4. Pull pre-built docker images 

If you are not interested in exploiting the gpu when using the framework, pull the `adherent-docker-dev` image (~7G) by:

```bash
docker pull ghcr.io/paolo-viceconte/adherent-docker-dev:latest
```

On the contrary, if you want to configure a setup allowing to exploit the gpu for adherent, pull the `adherent-docker-dev-gpu` image (~10.5G) by:

```bash
docker pull ghcr.io/paolo-viceconte/adherent-docker-dev-gpu:latest
```

## 5. Customize `devenv` container launch configuration files

Customize `~/git/devenv_fork/adherent_conf/<image>.yml` content as follows:

- name the user ("pviceconte" in the original file) exactly as the user of the host machine
- set the YARP_NAME_SPACE environment variable accordingly
- insert your own username and email for git

where `<image>` is: 
- `adherent_dev` for the basic cpu-only setup (you will not be able to interactively generate trajectories in this setup)
- `adherent_dev_joystick` for the cpu-only setup with the possibility of using a joystick for generating trajectories
- `adherent_dev_gpu` for the gpu setup (useful for training)
- `adherent_dev_joystick_gpu` for a full setup enabling both training with gpu and trajectory generation via joystick


## 6. Configure local ADHERENT repo

Clone the ADHERENT repo:

```bash
cd ~/git
git clone https://github.com/ami-iit/paper_viceconte_2021_ral_adherent.git adherent
```

Download and unzip the dataset:

```bash
cd adherent
rm -rf datasets
curl -O https://zenodo.org/record/6201915/files/datasets.zip
unzip datasets.zip
rm datasets.zip
```

## 7. GPU configuration - part 1 (optional) 

If you want to use the `adherent_dev_gpu` or the `adherent_dev_joystick_gpu` image listed in Step 5 above, carry out the custom gpu configuration on your laptop. Install the drivers, enable the gpu and (after reboot) check that the gpu can be actually seen, for instance by:

```bash
cat /proc/driver/nvidia/gpus/0000\:01\:00.0/information 
nvidia-smi
```

<details>
<summary>For Nvidia GeForce 30 series GPU onwards :warning:</summary>

Add the Nvidia Docker Engine repository:

```
curl -s -L https://nvidia.github.io/nvidia-docker/gpgkey | \
  sudo apt-key add -
distribution=$(. /etc/os-release;echo $ID$VERSION_ID)
curl -s -L https://nvidia.github.io/nvidia-docker/$distribution/nvidia-docker.list | \
  sudo tee /etc/apt/sources.list.d/nvidia-docker.list
sudo apt-get update
```

And then install the `nvidia-docker2` plugin:

```
sudo apt-get install -y nvidia-docker2
sudo pkill -SIGHUP dockerd
```


</details>



## 8. Joystick configuration (optional)

If you want to use the `adherent_dev_joystick` or the `adherent_dev_joystick_gpu` image listed in Step 5 above, carry out the following joystick configuration. Connect the joystick to your laptop via bluetooth or usb and make sure that it can be seen as `js0` by running:

```bash
cat /dev/input/js0
```

and checking that when you press random buttons the device actually streams data (although non-ascii characters will appear on the terminal).

<details>
<summary>Troubleshooting</summary>

If the above test fails, check first that the joystick has been successfully connected to your laptop by verifying that the device appears in the output of `dmesg`. 

Then, look for other possible identifiers of the device `js<N>` in the `/dev/inputs/` folder and repeat the check of running `cat /dev/input/js<N>` for each of them. Once you find the correct identifier, edit the `devices` field of `docker-compose.yml` file (see Section 5 below) accordingly.


</details>

## 9. Launch the docker container

```bash
cd ~/git/devenv_fork/adherent_conf
devenv -f <image>.yml up -d
docker exec -it <image> gosu $(whoami) bash
```

where `<image>` is one of the possibilities listed in Step 6 above. Notice that:
- for `adherent_dev_gpu`, Step 7 above needs to be followed first
- for `adherent_dev_joystick`, Step 8 above needs to be followed first 
- for `adherent_dev_joystick_gpu`, both Step 7 and Step 8 above need to be followed first

## 10. Install ADHERENT

Install ADHERENT in editable mode within the docker container by:

```bash
cd ~/git/adherent
pip install -e .
```

## 11. GPU configuration - part 2 (optional)

If you used the `adherent_dev_gpu` or the `adherent_dev_joystick_gpu` image listed in Step 5 above, check that the gpu can be seen within the container by: 

```bash
cat /proc/driver/nvidia/gpus/0000\:01\:00.0/information 
nvidia-smi
```
 
Then check that the gpu can be seen by installing and launching `ipython` by:
```
python -m pip install ipython
python -m IPython
```

and then running in the interactive window:

```bash
import tensorflow as tf
tf.config.list_physical_devices('GPU')  
```

where the output returned by the last command should include the gpu, i.e. should not be `[]`.


## 12: Stop the docker container

Type `exit` to exit the current terminal within the docker container and then run:

```bash
docker stop <image>
```

where `<image>` is the one chosen at Step 9 above. 

At this stage, you will have a stopped container, ready to be activated again to follow the the [ADHERENT scripts execution (development)](https://github.com/paolo-viceconte/paper_viceconte_2021_ral_adherent/wiki/ADHERENT-scripts-execution-(development)).  Notice that, if you want to prepare more than one of the possible containers listed in Step 9 above, you need to repeat Steps 9, 10 (optionally), 11 and 12 for each of them.
