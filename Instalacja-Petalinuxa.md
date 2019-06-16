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