# Alle Elenatas bis XII und Elenata2025WM haben diesen IC.

Ich nutze ab dem RaspberryPi Model 3 Revision B+ einen USB Stick zum Booten  
**[Intenso Slim Line, 8 GB USB-Stick, USB 3.2 Gen 1x1, schwarz]**  
Diese Anleitung funktioniert auch mit einer SDCard.  
  
[Raspberry Pi Imager](https://www.raspberrypi.com/software/)  
Model nichts auswählen / Betriebssystem -> ( other ) -> Raspberry Pi OS Lite 32-bit oder 64-bit  
  
bcm2708.vc_i2c_override=1  
Kernel darf GPU-reserviertes I²C direkt benutzen  
1. Nur nötig, wenn du ein Board hast, das direkt I²C für Audio oder HATs braucht.  
1. Keine Auswirkungen auf normale Pi-Hardware, solange kein Konflikt besteht.  
  
sudo su  
  
nano /boot/firmware/cmdline.txt  
Anhängen -> bcm2708.vc_i2c_override=1 <- kein Enter drücken alles in eine Zeile ohne Umbruch  
Beispielausgabe...bei Euch steht hinter root=PARTUUID etwas anderes.  
console=serial0,115200 console=tty1 root=PARTUUID=7f99afd9-02 rootfstype=ext4 fsck.repair=yes rootwait bcm2708.vc_i2c_override=1  
  
Die Datei /boot/firmware/config.txt alle Zeilen löschen ( nicht die Datei selber löschen )  
  
spi und i2c mit der raspi-config einschalten  
Die Datei sollte nun zwei Einträge mehr besitzen.  
Wir öffnen diese und setzten an erste Stelle dtoverlay=rpi-proto  
Die Datei sollte nun so aussehen.  
dtoverlay=rpi-proto  
dtparam=spi=on  
dtparam=i2c_arm=on  
  
nano /etc/initramfs-tools/initramfs.conf dort   
MODULES=most  
  
Jetzt ist es wichtig alles im Alsamixer bis auf die letzten drei Schalter unmuten, sonst kommt auch der IO Fehler.  
Mit F4 zum Capture wechseln und Line mit den Richtungstasten anwählen und mit der Leertaste CAPTURE aktivieren.  
 
speaker-test -Dplughw:sndrpiproto -c2 -l -f 1750 sine  