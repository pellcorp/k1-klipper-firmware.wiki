# Compiling Firmware

For K1 we need to prebuild the firmware for the Nozzle, Bed and MCU.  Normally this stuff would be built by klipper on the host (such as a rpi), unfortunately a K1 does not have a gcc compiler and it would probably be pretty slow anyway.

So we need to prebuild:

- noz, mcu and bed

**Note:** Technically for our purposes we don't actually need to build the bed firmware as we are not using it for leveling, however we will end up merging an open source solution to be able to use the leveling sensors in the bed at some point.

# Building Nozzle, Bed and Mcu

There are 3 targets to be built:

- mcu
- nozzle
- bed

You can build them all by just running the build.sh script:

```
docker run -ti -v $PWD:$PWD pellcorp/k1-klipper-fw-build $PWD/build.sh
```

```
$ ls outfw/
bed0_110_G21-bed0_012_000.bin  mcu0_120_G32-mcu0_011_000.bin  noz0_120_G30-noz0_015_000.bin
```

These new firmware need to be committed to the klipper repo

# Reference

- https://github.com/cryoz/K1_Series_Klipper 

The very useful build.sh script solution from cryoz was merged to this repo to make building all 3 firmware bin much simpler, I adjusted the scripts a little and added the new one for the host.

- https://github.com/xand3r40r93/CR4CU220812S11/blob/v1.2.9.15/usr/share/klipper/src/configs/%E4%B8%B2%E5%8F%A3%E5%8D%87%E7%BA%A7MCU%E5%9B%BA%E4%BB%B6.md

- https://github.com/cryoz/K1_tenso_manual/blob/main/README_ENG.md
