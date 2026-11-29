i# SI · UT2 — Ficha de taller: montaje y revisión de un ordenador

## 1. Orden de trabajo

**Fecha:** 16/11/2026  **Puesto:** 1  **Equipo / etiqueta:** A

**Integrantes del grupo (2 o 3):**

1. Nombre y apellidos: Clemente Gallego Pérez
2. Nombre y apellidos: Pablo Quiros Dominguez 

> **Equipo A:** ordenador de prácticas utilizado para el montaje o la revisión. Puede estar averiado; no se exige que arranque.
>
> **Equipo B:** vuestro propio ordenador funcional. Se utiliza a partir del apartado 9 para analizar el arranque y el hardware desde Linux.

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

**No abráis la fuente ni forcéis piezas.** Ante daños o baterías, avisad al profesor.

## 4. Componentes identificados ·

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

Registrad únicamente lo que hayáis hecho; marcad **N/P** si no procede.

| Operación | Hecho | N/P | Foto / observaciones |
|---|:---:|:---:|---|
| Apertura y fotos iniciales | ☐ | ☐ | |
| Desconexión y organización de cables | ☐ | ☐ | |
| Desmontaje / montaje de memoria | ☐ | ☐ | |
| Revisión / montaje de almacenamiento | ☐ | ☐ | |
| CPU y disipador, si se autoriza | ☐ | ☐ | |
| Tarjetas de expansión | ☐ | ☐ | |
| Reconexión y orden de cables | ☐ | ☐ | |
| Cierre y limpieza del puesto | ☐ | ☐ | |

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

**¿Encendido autorizado?** ☐ Sí  ☐ No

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

________________________________________________________________________

________________________________________________________________________

No cambiéis ajustes de UEFI sin indicación del profesor. Si no podéis acceder, indicadlo.

## 10. Linux: procesador · `lscpu`

Ejecutad `lscpu`. Adjuntad la salida revisada o indicad si el comando falla.

**Modelo / CPU presentada a Linux:** _______________________________________

**Arquitectura:** ____________________  **CPU lógicas visibles:** ______________

**¿Qué diferencia hay entre núcleo e hilo? ¿Qué podéis concluir de la salida?**

________________________________________________________________________

________________________________________________________________________

## 11. Linux: memoria · `free -h`

Adjuntad las salidas de los comandos. Si alguno falla o no está disponible, anotadlo. Antes de entregarlas, ocultad usuarios, nombres de equipo, números de serie y UUID. En una máquina virtual pueden mostrarse recursos virtuales, no el hardware físico completo.

**Memoria total:** ____________________  **Memoria disponible:** ______________

**¿Qué significa «disponible» y por qué puede diferir de «libre»?**

________________________________________________________________________

________________________________________________________________________

## 12. Linux: almacenamiento · `lsblk`

**Disco identificado:** ___________________________________________________

**Partición y punto de montaje, si aparecen:** ________________________________

**Explicad la diferencia entre disco, partición y punto de montaje:**

________________________________________________________________________

________________________________________________________________________

## 13. Linux: dispositivos · `lspci` y `lsusb`

**Dispositivo 1 y función:** ________________________________________________

**Dispositivo 2 y función:** ________________________________________________

**¿Por qué podría no aparecer un componente físico o mostrarse de otra forma en una máquina virtual?**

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

________________________________________________________________________

________________________________________________________________________

**¿Qué relación existe entre el montaje y la información de Linux? Recordad que son equipos distintos.**

________________________________________________________________________

________________________________________________________________________

**¿Qué haríais de otra manera en un próximo montaje?**

________________________________________________________________________

________________________________________________________________________

Antes de entregar:

- [ ] Ficha completa.
- [ ] Fotos identificadas.
- [ ] Salidas de Linux revisadas.
