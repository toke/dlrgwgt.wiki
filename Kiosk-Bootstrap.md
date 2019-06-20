Boostrap des Raspis


https://wiki.debian.org/RaspberryPi3
```
wget https://people.debian.org/~gwolf/raspberrypi3/20190206/20190206-raspberry-pi-3-buster-PREVIEW.img.xz
xzcat 20190206-raspberry-pi-3-buster-PREVIEW.img.xz | dd of=/dev/sdX bs=64k oflag=dsync status=progress
```

Danach sollte bereits Provisionierung mit Ansible → [dlrgwgt_kiosk_ansible](https://github.com/toke/dlrgwgt_kiosk_ansible) möglich sein.

