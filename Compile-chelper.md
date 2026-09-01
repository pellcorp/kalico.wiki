## Compiling Klipper

For the Nozzle, MCU and Leveling firmware please refer to https://github.com/pellcorp/k1-kalico-firmware/

For K1 we also need to prebuild the klippy/chelper.  Normally this stuff would be built by klipper on the host (such as a rpi), unfortunately a K1 does not have a gcc compiler and it would probably be pretty slow anyway.

So we need to prebuild:

- klipper/chelper/c_helper.so

# C Helper SO

```
cd klippy/chelper
docker run -ti -v $PWD:$PWD pellcorp/k1-klipper-fw-build /bin/bash -c "cd $PWD && make clean && make"
```

You must commit the c_helper.so, to prevent klipper trying to recompile it at runtime.

This new firmware need to be committed to klipper repo
