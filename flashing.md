Om te kunnen flashen is de usb naar TTL converter nodig, connecteer io0 naar gnd om de module in flash modus te krijgen.
Connecteer als laatste de 3,3V. Hierdoor start de module op (zonder batterijen).
download de laatste tasmota firmware (tasmota.bin):
http://thehackbox.org/tasmota/release/

zodra de module spanning heeft start je py flasher op en laad je het tasmota.bin bestand.

![](https://github.com/DenDeze/LSC/blob/master/Knipsel2.PNG)


Na het flashen kan de usb naar ttl connector uitgetrokken worden.

Hierop is het handig om de batterijen te plaatsen in de module.
Na het plaatsen van de batterijen op de knop achter op het device drukken waardoor deze tasmota opstart, aangezien de tuya chip maar even opstart is het aan te raden de usb naar ttl converter weer in te steken zodat de ESP chip continu spanning krijgt om de configuratie af te maken.

Start termite op en volg de stappen op de pagina's afhankelijk van het device:

[Deur Sensor](https://github.com/DenDeze/LSC/wiki/deur-sensor)

[PIR](https://github.com/DenDeze/LSC/wiki/pir)

![](https://github.com/DenDeze/LSC/blob/master/Knipsel3.PNG)
