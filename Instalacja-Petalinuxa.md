## BRAM i GPIO
### Hardware `Zybo Zynq-7000`
![alt text](https://github.com/andrewPompa/fpga-slow-control/blob/master/docs/bram-with-gpio.jpg "BRAM controller z GPIO")
Po przejściu wszystkich kroków generacji, Vivado stworzyło pliki `hw-decription` które można wykorzystać jako podstawę do zbudowania petalinux-a

Ethernet nie działa od razu, [zmiany jakie należy wprowadzić](http://igorfreire.com.br/blog/#zynq-ethernet-interface-zybo-board)
### Konfiguracja dystrybucji
```
petalinux-create --type project --template zynq --name bram-gpio
cd <hardware-project-location.sdk>
petalinux-config --get-hw-description -p <petalinux-project-location>
cd <petalinux-project-location>
petalinux-config -c rootfs
``` 
Dodajemy odpowiednie biblioteki. Do wysyłki plików do FPGA przez USB konieczne jest wykorzystanie `sz/rz` czyli `lrzsz`: `Configuration → Filesystem Packages  → console  → network  → lrzsz`

`petalinux-config -c kernel`
Dodanie odpowiednich bibliotek do kernel-a linux-a np. `python`
``` 
petalinux-build
cd images/linux/
petalinux-package --boot --fsbl zynq_fsbl.elf --fpga bram_example_wrapper.bit --uboot --force
 ```
Wygenerowane pliki `images/linux/BOOT.BIN` i `images/linux/image.ub` przenosimy na kartę SD
### Kroki instalacji dla `Zynq UltraScale+ ZCU102`
**v1**, [informacje o komendach](https://www.xilinx.com/support/documentation/sw_manuals/xilinx2016_4/ug1157-petalinux-tools-command-line-guide.pdf), [ubuntu na zc102](https://xilinx-wiki.atlassian.net/wiki/spaces/A/pages/18841937/Zynq+UltraScale+MPSoC+Ubuntu+part+2+-+Building+and+Running+the+Ubuntu+Desktop+From+Sources), [programowanie fpga z poziomu linuxa](https://xilinx-wiki.atlassian.net/wiki/spaces/A/pages/18841847/Solution+ZynqMP+PL+Programming#SolutionZynqMPPLProgramming-KernelConfiguration):
```
petalinux-create --type project --template zynqMP --name slow-control-v1
cd ../../hardware/
petalinux-config --get-hw-description -p ~/fpga/petalinux/slow-control-v1/
petalinux-config -c kernel
petalinux-config -c rootfs
petalinux-build
petalinux-build -c bootloader -x distclean
petalinux-package --boot --fsbl images/linux/zynqmp_fsbl.elf --u-boot images/linux/u-boot.elf

```

### Kroki instalacji dla `Zynq UltraScale+ ZCU104`
```
petalinux-create --type project --template zynqMP --name zcu104-bram-test
cd ../hardware/zcu-104-bram/bram-test.sdk/
petalinux-config --get-hw-description -p ~/fpga/petalinux/zcu104-bram-test/
cd ~/fpga/petalinux/zcu104-bram-test/
petalinux-config -c kernel
petalinux-config -c rootfs
petalinux-build -v
cd linux/kernel
petalinux-package --boot --cpu a53_x64 --fpga design_1_wrapper.bit  --u-boot u-boot.elf --force
```

### Przydatne komendy
* dmesg - logi z uruchomienia linuxa