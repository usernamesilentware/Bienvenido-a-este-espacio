---
layout: post
title: "Dual Channel: ¿Por qué dos módulos de RAM rinden más que uno?"
date: 2026-12-12
excerpt: "Dos carriles son mejores que uno: Descubre cómo el canal dual duplica el ancho de banda de tu memoria RAM y por qué importa en qué ranuras la instalas."
---

Imagina una autopista con un solo carril: por muy rápidos que sean los autos, solo pasan en fila. Si le agregas un segundo carril, circulan el doble de autos al mismo tiempo. El **Dual Channel** (canal dual) hace exactamente eso con la memoria RAM de tu computadora.

## ¿Qué es un canal de memoria?

El procesador se comunica con la RAM a través de un **controlador de memoria**, y ese controlador envía y recibe datos por **canales**. Cada canal tradicional tiene un ancho de **64 bits**, es decir, mueve 8 bytes de datos por cada transferencia.

Con **un solo canal**, toda la memoria comparte esa única vía de 64 bits.

## ¿Qué cambia con Dual Channel?

Con dual channel, el controlador usa **dos canales de 64 bits al mismo tiempo**, uno por cada módulo de RAM. En total son 128 bits de datos circulando en paralelo, y el ancho de banda teórico se duplica.

El cálculo es sencillo:

**Ancho de banda = velocidad (MT/s) × ancho del canal (8 bytes) × número de canales**

| Memoria | Un canal | Dos canales |
|---|---|---|
| DDR4-3200 | 25,6 GB/s | 51,2 GB/s |
| DDR5-5600 | 44,8 GB/s | 89,6 GB/s |

*Ejemplo: DDR4-3200 realiza 3200 millones de transferencias por segundo × 8 bytes = 25 600 MB/s, o sea, 25,6 GB/s por canal.*

## Ganged y unganged, son dos formas de trabajar

En las primeras implementaciones, los dos canales se fusionaban en un único bus ancho de 128 bits (modo *ganged*). Hoy, los sistemas modernos suelen usar el modo *unganged*: mantienen **dos canales independientes de 64 bits** que el controlador puede atender por separado, lo que da más flexibilidad.

## ¿Y en DDR5?

La memoria DDR5 agrega un detalle: **cada módulo ya trae dos subcanales independientes de 32 bits**, mientras que en DDR4 cada módulo tiene un solo canal de 64 bits. Por eso, con dos módulos DDR5 en dual channel, el sistema trabaja con **cuatro subcanales** en total.

## La realidad de la teoría frente a práctica

Esos números son el máximo teórico. En el uso real, la mejora **depende de lo que hagas**. En algunas pruebas con juegos la diferencia fue de apenas alrededor de un 5 %, y en otras fue mucho mayor. Suele notarse más en tareas que mueven mucha memoria, como edición de video, juegos exigentes o equipos con gráficos integrados que usan la RAM del sistema.

## Cómo instalar los módulos correctamente

Para activar dual channel, los módulos deben ir en ranuras que pertenezcan a **canales distintos**:

- Casi todas las placas madre marcan las ranuras con **colores**: los módulos van en las del mismo color.
- En muchas placas con cuatro ranuras, la pareja correcta suele ser la 2 y la 4 contando desde el procesador, pero **revisa el manual de tu placa**, porque varía según el modelo.
- Lo ideal es comprar un **kit** de dos módulos, que ya viene emparejado de fábrica.

## ¿Qué pasa si los módulos son diferentes?

- **Distinta velocidad:** el sistema suele funcionar, pero todos los módulos trabajan a la velocidad del más lento.
- **Distinta capacidad:** en procesadores Intel existe el **Flex Mode**. Por ejemplo, con un módulo de 8 GB y otro de 16 GB, los primeros 8 GB de cada uno funcionan en dual channel y los 8 GB restantes del módulo grande funcionan en single channel. Se obtiene un beneficio parcial, no ninguno.

## Cómo comprobar si lo tienes activo

- **Con CPU-Z** (programa gratuito): en la pestaña *Memory*, el campo *Channel #* muestra si estás en modo Dual o Single.
- **En Windows**, con PowerShell, puedes ver en qué ranuras está cada módulo:

```
Get-CimInstance Win32_PhysicalMemory | Select-Object BankLabel, DeviceLocator, Capacity, Speed
```

- **En Linux:**

```
sudo dmidecode -t memory
```

## Errores comunes

- Instalar los dos módulos en ranuras del **mismo canal**: la PC funciona, pero en single channel.
- Usar **un solo módulo grande** cuando podrías usar dos más pequeños que sumen lo mismo.
- No activar el perfil de velocidad (XMP o EXPO) en la BIOS y dejar la memoria a su velocidad base.

## Conclusión

Dual channel no hace que la memoria sea más rápida por sí sola: abre un segundo camino para que los datos viajen en paralelo. Instalar bien dos módulos iguales es una de las mejoras más baratas y sencillas que puedes hacer en una PC.

## Fuentes

- [Wikipedia: Multi-channel memory architecture](https://en.wikipedia.org/wiki/Multi-channel_memory_architecture)
- [Intel: Memory controller organization modes (Flex Memory)](https://edc.intel.com/content/www/us/en/design/products-and-solutions/processors-and-chipsets/core-ultra-200h-and-200u-series-processors-datasheet-volume-1-of-2/system-memory-controller-organization-mode)
