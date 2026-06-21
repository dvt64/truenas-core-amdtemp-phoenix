# TrueNAS Core 13.3 amdtemp-phoenix
Kernel module supporting temperature output for AMD Ryzen Phoenix CPUs (e.g. 8400F) for TrueNAS Core 13.3. Works when stock amdtemp/amdsmn are compiled into the kernel.

## Install sources

  cp -R sys/dev/amdsmn_phx /usr/src/sys/dev
  cp -R sys/dev/amdtemp_phx /usr/src/sys/dev
  cp -R sys/modules/amdsmn_phx /usr/src/sys/modules
  cp -R sys/modules/amdtemp_phx /usr/src/sys/modules

## Build

  cd /usr/src/sys/modules/amdsmn_phx && make && make install
  cd /usr/src/sys/modules/amdtemp_phx && make && make install

## Load (no reboot)

  kldload amdtemp_phx

## Autoload (/boot/loader.conf)

  amdtemp_phx_load="YES"

## Verify

  kldstat | grep phx
  sysctl dev.cpu | grep temperature
  sysctl dev.amdtemp_phx