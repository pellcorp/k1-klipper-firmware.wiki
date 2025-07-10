For K1 series of printers we need to prebuild the firmware for the Nozzle, Bed and MCU.  Normally this stuff would be built by klipper on the host (such as a rpi), unfortunately a K1 does not have a gcc compiler and it would probably be pretty slow anyway.

## Setup Docker

You can follow the instructions to get docker on Ubuntu: https://docs.docker.com/engine/install/ubuntu/#install-using-the-repository

```
sudo apt-get update && sudo apt-get install ca-certificates curl gnupg
sudo install -m 0755 -d /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
sudo chmod a+r /etc/apt/keyrings/docker.gpg
echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
sudo apt-get update
sudo apt-get install docker-ce docker-ce-cli containerd.io docker-buildx-plugin
```

Add yourself to the docker group with:

```
sudo usermod -a -G docker $USER
```

You will likely have to logout and back in again for this to work, otherwise you will get permission denied when trying to run docker, I strongly recommend **against** using sudo, because the build process writes files locally and if you run as sudo the files will be saved with root permissions and cause issues.

## Building Nozzle, Bed and Mcu

Technically for our purposes we don't actually need to build the `bed` firmware as we are not using it for leveling, but the scripts build it and you can just ignore it.

There are 3 targets to be built:

- mcu
- nozzle
- bed

First of all you need to clone the repo locally:

```
git clone https://github.com/pellcorp/k1-klipper-firmware
cd k1-klipper-firmware
```

You can build them all by just running the build.sh script:

```
docker run -ti -v $PWD:$PWD pellcorp/k1-klipper-fw-build $PWD/build.sh
```

```
$ ls outfw/
bed0_110_G21-bed0_012_000.bin  mcu0_120_G32-mcu0_011_000.bin  noz0_120_G30-noz0_015_000.bin
```

These new firmware need to be committed to the klipper repo

## Reference

- https://github.com/cryoz/K1_Series_Klipper 

The very useful build.sh script solution from cryoz was merged to this repo to make building all 3 firmware bin much simpler, I adjusted the scripts a little and added the new one for the host.

- https://github.com/xand3r40r93/CR4CU220812S11/blob/v1.2.9.15/usr/share/klipper/src/configs/%E4%B8%B2%E5%8F%A3%E5%8D%87%E7%BA%A7MCU%E5%9B%BA%E4%BB%B6.md

- https://github.com/cryoz/K1_tenso_manual/blob/main/README_ENG.md
