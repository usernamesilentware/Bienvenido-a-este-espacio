---
layout: post
title: "Conexión por USB: cómo tu teléfono se convierte en una tarjeta de red"
date: 2026-12-12
excerpt: "Descubre qué ocurre dentro del cable: cómo tu teléfono se presenta ante la PC como un adaptador de red y le da acceso a internet."
---

¿Alguna vez activaste la opción **conexión a red por USB** y tu PC se conectó a internet sin Wi-Fi? Detrás de ese botón ocurre una pequeña cadena de eventos en la que el teléfono deja de ser solo un dispositivo de carga y pasa a comportarse como una **tarjeta de red externa**.

## ¿Qué es la conexión a red por USB?

También se conoce como *USB tethering* o anclaje de red por USB. Permite que una PC use la conexión a internet del teléfono a través del cable. Está disponible en Android desde la versión 2.2 y suele ser más estable que compartir internet por Wi-Fi, además de gastar menos energía que los métodos inalámbricos.

## ¿Qué ocurre cuando lo activas?

1. **Conexión física.** Al conectar el cable, la PC detecta un dispositivo USB. Por defecto, el teléfono ofrece funciones como carga o transferencia de archivos.
2. **Cambio de función.** Al activar la opción de red, el teléfono cambia las funciones USB que ofrece y se presenta como un **adaptador de red Ethernet virtual**.
3. **Detección en la PC.** El sistema operativo reconoce ese adaptador nuevo y carga el controlador que corresponde.
4. **Configuración automática.** El teléfono actúa como **servidor DHCP, servidor DNS y puerta de enlace** de esa pequeña red de dos equipos. Por eso la PC recibe una dirección IP sin que tengas que configurar nada.
5. **Salida a internet.** El teléfono enruta el tráfico de la PC hacia su propia conexión (datos móviles o Wi-Fi), traduciendo las direcciones mediante NAT, de modo que para internet todo parece venir del teléfono.

```
PC  <--- cable USB (red virtual) --->  Teléfono  <--- datos móviles --->  Internet
```

## ¿Qué protocolos se usan?

El adaptador virtual se construye con uno de estos estándares:

- **RNDIS:** creado por Microsoft. Ha sido el más usado en teléfonos Android, aunque en Linux se está dejando de lado en favor de NCM.
- **CDC-ECM:** un estándar USB para emular una tarjeta Ethernet.
- **CDC-NCM:** una versión más moderna y eficiente, que se está volviendo más común en teléfonos recientes.

## Cómo comprobarlo en tu PC

Con el teléfono conectado y la opción activada, abre una terminal y revisa:

**En Windows** (Símbolo del sistema):

```
ipconfig /all
```

Debería aparecer un adaptador Ethernet nuevo con una IP asignada por el teléfono. También lo verás en el Administrador de dispositivos, dentro de *Adaptadores de red*.

**En Linux:**

```
ip addr
lsusb
dmesg | tail
```

Con `ip addr` verás una interfaz nueva (suele llamarse `usb0` o similar); con `dmesg` verás qué controlador se cargó (por ejemplo, `rndis_host`).

Para probar la salida a internet:

```
ping 8.8.8.8
```

## Problemas frecuentes

- **No pasa nada al conectar:** puede ser un cable que solo sirve para cargar y no transmite datos. Prueba con otro cable.
- **La opción aparece desactivada:** suele habilitarse solo cuando el cable ya está conectado.
- **En Linux no aparece la interfaz:** puede faltar cargar módulos como `rndis_host`, `cdc_ether` o `usbnet`.

## Conclusión

Con un solo cable, el teléfono se convierte en una tarjeta de red, un servidor DHCP y un router pequeño. Entender esta cadena ayuda a diagnosticar fallas y a ver en la práctica conceptos de redes como direccionamiento IP, puerta de enlace y NAT.

## Fuentes

- [ArchWiki: Android tethering](https://wiki.archlinux.org/title/Android_tethering)
- [Gentoo Wiki: Android USB tethering](https://wiki.gentoo.org/wiki/Android_USB_tethering)

  ![Cable USB conectando el teléfono a la PC]({{ "/assets/images/telefono.jpg" | relative_url }})
