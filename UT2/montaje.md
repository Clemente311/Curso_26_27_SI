

# SI · UT2 - Ficha de taller: montaje y revisión de un ordenador

## 1. Orden de trabajo

**Fecha:** 16/11/2026  **Puesto:** 1  **Equipo / etiqueta:** A

**Integrantes del grupo (2 o 3):**

1. Nombre y apellidos: Clemente Gallego Pérez
2. Nombre y apellidos: Pablo Quiros Dominguez 

> **Equipo A:** ordenador de prácticas utilizado para el montaje o la revisión. Puede estar averiado; no se exige que arranque.
>
> **Equipo B:** vuestro propio ordenador funcional. Se utiliza a partir del apartado 9 para analizar el arranque y el hardware desde Linux.
Antes de empezar, organizar¡a las piezas y las herramientas, identificar¡a los componentes y anotar¡a el orden de los pasos para trabajar con m s cuidado y cometer menos errores.

## 2. Recepción e inspección visual · Equipo A

**Trabajo previsto:**

- [x] Desmontaje y montaje
- [ ] Revisión / diagnóstico
- [ ] Otro: ___________________________________

**Estado al recibirlo:**

- [x] Completo

- [ ] Faltan piezas
- [ ] Sucio
- [ ] Daños visibles

**Síntomas conocidos, piezas ausentes o daños observados:**

Falta una de las bahias traseras

## 3. Seguridad y preparación · Equipo A

- [x] Equipo desconectado de la corriente y de los periféricos.
- [ ] Botón de encendido pulsado tras desconectar.
- [ ] Superficie despejada y piezas organizadas.
- [ ] Estado inicial y conexiones fotografiados.

**Herramientas utilizadas:** Destornillador de estrella 

**No abrais la fuente ni forcéis piezas.** Ante daños o baterías, avisad al profesor.

## 4. Componentes identificados : Equipo A

Equipo A: Anotad lo que podáis verificar. Si no se distingue, escribid «no identificado».

| Componente | Marca / modelo | Dato observado |
|---|---|---
| Placa base |GYGABYTE (GA-H81M-D2V) |La ranura PCIE esta bacia |
| Procesador | INTEL PENTIUM 63220 | La pasta térmica estaba fresca | 
| RAM |Kington (KUR16N11S8/4) | El siguiente no tenia pegatina (modulos microm)|
| Almacenamiento | WD 500GB (WMC2E8914528) | Sin daños visibles |
| Fuente | POWER MAN 300W (80 PLUS BRONCE) | Enciende el equipo y no presenta anomalías visibles |
| Disipador / ventilador | INTEL STOCK | Limpio, bien fijado y funcionando correctamente  |
| Tarjetas / otros | Sin GPU dedicada y una tarjeta de red Tp link PCI express 300 mbps por s | Tarjeta de red instalada |

## 5. Conexiones y observaciones · Equipo A

Identificad y marcad las conexiones presentes y comprobadas:

- [x] Alimentación de la placa
- [x] Alimentación de la CPU
- [x] Ventilador de la CPU
- [x] Datos de almacenamiento
- [x] Alimentación del disco
- [x] Panel frontal

**¿Hay algún cable suelto, conector dañado o conexión que no sepáis identificar?**

Hay cables sueltos de la fuente de alimentacion SATA

**Fotografías de referencia (nombre de archivo o ubicación):**

________________________________________________________________________

No retiréis la CPU ni el disipador sin indicación del profesor. Si se retira el disipador, consultad sobre limpieza y pasta térmica antes de volver a instalarlo.

## 6. Registro del trabajo · Equipo A

Registrad únicamente lo que hayais hecho; marcad **N/P** si no procede.

| Operación | Hecho | N/P | Foto / observaciones |
|---|:---:|:---:|---|
| Apertura y fotos iniciales | ¿ | ¿ | |
| Desconexión y organización de cables | ¿ | ¿ | |
| Desmontaje / montaje de memoria | ¿ | ¿ | |
| Revisión / montaje de almacenamiento | ¿ | ¿ | |
| CPU y disipador, si se autoriza | ¿ | ¿ | |
| Tarjetas de expansión | ¿ | ¿ | |
| Reconexión y orden de cables | ¿ | ¿ | |
| Cierre y limpieza del puesto | ¿ | ¿ | |

## 7. Incidencia o reparación · Equipo A

**Problema encontrado / hipótesis** (si no hay, indicadlo):

________________________________________________________________________

________________________________________________________________________

**Acción realizada y resultado observado:**

________________________________________________________________________

________________________________________________________________________

________________________________________________________________________

## 8. Comprobación final · Equipo A

- [ ] Piezas sujetas.
- [ ] RAM encajada.
- [ ] Cables revisados.
- [ ] Sin tornillos sueltos.
- [ ] Ventilador de CPU conectado.
- [ ] Puesto recogido.
se perfectamente que has estado bastante jodido de salud mental estos £ltimos meses y eso me jode porque no he estado hay para echarte una mano. Solo puedo decirte que TODO ESTA BIEN
**¿Encendido autorizado?** SI ¿  NO ¿ 

**Equipo:** [x] Portátil  [] Sobremesa  [] Otro: ___________________________ Antes de empezar, organizar las piezas y las herramientas, identificar los componentes y anotar el orden de los pasos para trabajar con mas cuidado y cometer menos errores.
**Resultado / motivo:** ___________________________________________________

________________________________________________________________________

Una observación no demuestra por sí sola la causa de una avería.

---

## 9. Identificación y arranque · Equipo B

Utilizad vuestro propio ordenador funcional para los siguientes apartados.

**Equipo:** [x] Portátil  [] Sobremesa  [] Otro: ___________________________ 

**Linux:** [] Instalado directamente  [x] Máquina virtual

**Sistema operativo y versión:** 

Linux en WSL: [Ubuntu 26.04.1 LTS].

Windows 11 Pro [26H2]

**Si es virtual: sistema anfitrión y programa de virtualización:** ______________

**¿Arranca con normalidad? ¿Qué observáis desde el encendido hasta el inicio?**

El portátil arranca con normalidad. Al encenderlo, realiza las primeras comprobaciones, aparece el logotipo de Lenovo y después se carga el sistema operativo hasta la pantalla de inicio de sesión.

**¿Qué es el POST y en qué se diferencia de la UEFI y del sistema operativo?**

El POST es una comprobación inicial que realiza mi equipo cuando se enciende para revisar que los componentes básicos pueden funcionar. La UEFI es el firmware que inicia mi equipo y organiza el comienzo del arranque (busca desde dónde cargar el sistema. El sistema operativo se carga después y permite usar el ordenador y sus programas)

**¿Habéis accedido a la UEFI o consultado información de ella? ¿Qué dato habéis visto?**

he accedido a la UEFI y he consultado la pestaña de Información. He visto el modelo (Legion Y540-15IRH-PG0), el procesador Intel Core i7-9750H y 16 384 MB de memoria. No he cambiado ningún ajuste, todo esta tal y como lo encontre.


No cambiéis ajustes de UEFI sin indicación del profesor. Si no podéis acceder, indicadlo.

## 10. Linux: procesador · `lscpu`

Ejecutad `lscpu`. Adjuntad la salida revisada o indicad si el comando falla.

**Modelo / CPU presentada a Linux:** Intel(R) Core(TM) i7-9750H CPU @ 2.60GHz

**Arquitectura:** x86_64    **CPU lógicas visibles:** 12

**¿Qué diferencia hay entre núcleo e hilo? ¿Qué podéis concluir de la salida?**

Un núcleo es una unidad física de procesamiento del procesador y un hilo es una tarea que puede ejecutar. En la salida aparecen 6 núcleos por socket y 2 hilos por núcleo, por eso Linux muestra 12 CPU lógicas. Como estoy usando Linux mediante WSL, estos son los procesadores que Linux ve en ese entorno.

## 11. Linux: memoria · `free -h`

Adjuntad las salidas de los comandos. Si alguno falla o no está disponible, anotadlo. Antes de entregarlas, ocultad usuarios, nombres de equipo, números de serie y UUID. En una máquina virtual pueden mostrarse recursos virtuales, no el hardware físico completo.

**Memoria total:** 7,7 GiB  **Memoria disponible:** 7,1 GiB

**¿Qué significa «disponible» y por qué puede diferir de «libre»?**

Es una estimación de la memoria que Linux puede usar sin quedarse sin RAM. Puede incluir memoria usada como caché, que Linux libera cuando la necesitan los programas. Por eso puede ser distinta y que en esta salida es 7,0 GiB.

## 12. Linux: almacenamiento · `lsblk`

**Disco identificado:** sdd de 1TB

**Partición y punto de montaje, si aparecen:** discos (TYPE: disk) Y El disco sdd aparece montado en /mnt/wslg/distro y /

**Explicad la diferencia entre disco, partición y punto de montaje:**

El disco es el dispositivo de almacenamiento completo. Una partición es una división de ese disco. El punto de montaje es la ruta desde la que Linux accede a un sistema de archivos.


## 13. Linux: dispositivos · `lspci` y `lsusb`

**Dispositivo 1 y función:** ________________________________________________

**Dispositivo 2 y función:** ________________________________________________

**¿Por qué podra no aparecer un componente físico o mostrarse de otra forma en una máquina virtual?**

________________________________________________________________________

________________________________________________________________________

## 14. Duda técnica y uso crítico de IA

Podéis usar una IA de Internet. No compartáis datos personales ni información privada del centro. Sin acceso a IA, resolved la duda con una fuente técnica.

**Herramienta utilizada y fecha:** __________________________________________

**Pregunta planteada:**

________________________________________________________________________

**Respuesta resumida y afirmación concreta que decidisteis comprobar:**

________________________________________________________________________

________________________________________________________________________

**Fuente técnica o prueba utilizada y resultado:** confirmada / corregida / no verificada.

________________________________________________________________________

________________________________________________________________________

## 15. Valoración y entrega

**¿Qué paso fue más difícil y cómo lo resolvisteis?**

Uno de los pasos mas complicados ha sido la practica de desmontage y montage del equipo, ya que era mi primera vez haciendolo y tuve que hacerlo poco a poco. Al final sacamos la practica adelante haciendo fotos a todo y cada uno de los pasos que hicimos, y salio perfecto

**¿Qué relación existe entre el montaje y la información de Linux? Recordad que son equipos distintos.**

En el montaje pude ver los componentes de un equipo, mientras que Linux muestra información del equipo donde se está ejecutando. En mi caso, Linux funciona mediante WSL, que algunos datos pueden ser virtuales y no representar directamente el hardware físico del portátil.

**¿Qué haríais de otra manera en un próximo montaje?**

Seguiria un poco la dinamica que aplique antes de empezar, organizar las piezas y las herramientas, identificar los componentes y anotar el orden de los pasos para trabajar con más cuidado y cometer menos errores. Y una cosas muy importante es hacer fotos a cada uno de los pasos 

Antes de entregar:

- [x] Ficha completa.
- [x] Fotos identificadas.
- [x] Salidas de Linux revisadas.
