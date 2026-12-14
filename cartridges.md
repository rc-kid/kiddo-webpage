---
title: Cartridges
permalink: /cartridges/
prose: true
lead: Cartridges hold the firmware for kidDo as well as kid's creations to facilitate tangible sharing. But cartridges can also extend the device with extra hardware, allowing it to interface children's world in new ways.
---

The RP2350 inside kidDo has no flash memory of its own and each cartridge must contain at least a flash chip with the firmware. The cartridge also exposes 8 digital pins (HSTX capable) and 2 analog (or digital) pins connected directly to the CPU. With a generoud budget of 500mA at 3.3V, this allows the cartridges to carry radios, sensors, or measuring instruments. The [device page]({{ '/device/#cartridges' | relative_url }}) explains how the cartridge connects to the rest of the device.

Every cartridge is built on a single side of standard thickness PCB (1.6mm) which can be cheaply made by various suppliers. While ENIG finish is recommended for best connection durability, the more available HASL has been successfully tested in smaller prototype batches as well. The connector itself is only gold fingers printed on the PCB. Components must be SMT and are selected to be hand solderable for easy prototyping of new cartridge types (SOIC, 0805 and SOT23-6 at most) and the only other piece the cartridge needs is a plastic cover that can be 3D printed. 

The list below shows the existing cartridge types with their detailed information:


<br/><br/>

{% assign carts = site.cartridges | where: "listed", true | sort: "order" %}
<div class="list">
    {% for cart in carts %}
    {% include cartridge-item.html cart=cart %}
    {% endfor %}
</div>
