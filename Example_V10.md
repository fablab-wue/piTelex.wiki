# Example with V.10 Compact USB Interface


The teletypes TeKaDe FS200Z typically have a V.10 interface. The teletypes FS220Z have normally installed a TW39 interface (with ADo8 plug) but this can be exchanged by a V.10 interface which is provided by some military shops.

The V.10 interface cable is provided with a 25 pin Sub-D male plug.

> 
> **Important:**
>
> Some adapters are not supported correctly by **Linux**! The CTS detection does not work. The CTS is used to detect the teletype going online (LIN-button). There is no difference in description or device info to the working once.
>
> All adapters - also the newest CH340G - can not handle fast incoming characters with teletype setting on **Linux**.
>
> **The same adapters works correctly on Windows-PCs.**
>
> As long no Linux-guru can provide a solution for this problem, this interface is for **Windows-PCs only**! (see Raspberry Pi solution in other example)
> 

## Hardware

<img src="img/V.10.JPG" width="320px">

All you need is a CH340-USB-adapter with RS232 level and a adapter cable/case as seen in the picture.

### Schematics

<img src="img/V10AdapterEcho.png" width="300px">

> __For more electronic details see [Electronic for V.10](HW_V10).__

### Adapter Variants

<img src="img/V10AdapterVar1a.jpg" width="300px"> <img src="img/V10AdapterVar1b.jpg" width="300px"> <img src="img/V10AdapterVar1c.jpg" width="300px"> <img src="img/V10AdapterVar1d.jpg" width="300px">

<img src="img/V10AdapterVar2a.jpg" width="300px"> <img src="img/V10AdapterVar2b.jpg" width="300px">

