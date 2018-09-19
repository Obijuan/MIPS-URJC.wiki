![](https://github.com/Obijuan/MIPS-URJC/raw/master/wiki/MU-0/Intro-01.png)

# Descripción

El **MU-0** es un procesador MIPS ultra-minimalista, que se sintetiza en FPGAs libres, desarrollado en la Universidad Rey Juan Carlos. Es el primero de la familia MU, y por eso es deliberadamente pequeño. Está pensado para cargarse en la placa [Icezum Alhambra](https://github.com/FPGAwars/icezum/wiki), y usar sus **8 LEDs** y **dos pulsadores** para la **depuración** y **ejecución paso a paso** 

# Objetivos

Aprender **arquitectura de ordenadores** y **programación en ensamblador** con un **procesador físico**, que podemos tocar con las manos, y con el que podemos construir nuestros robots y artefactos. El **MU-0** es la base para aprender, y a partir de él se crean otros (MU-1, MU-2...) con más recursos y que permitan el desarrollo de aplicaciones específicas: robots sigue-líneas, automatismos, etc.

# Especificaciones del MU-0

* Compatible con el **formato de instrucciones** del **MIPS R3000**
* Memoria de programa de **8 palabras** (puede tener más, pero en MU-0 se fija a 8 para fines didácticos)
* Contador de programa de 3 bits, para direccionar esta memoria
* Instrucciones: NOP, BREAK, ADD, ADDIU, SUB, LW, SW, AND, OR, XOR, BEQ, BEQ,  J
* **4 registros de 8 bits**: $0, $1, $2, $3
* Ejecución de instrucciones paso a paso
* Selección del registro a visualizar en los LEDs
* Selección del modo de depuración: PC / Registros
* Compatible con el [simulador MARS](https://github.com/Obijuan/URJC-Gsyc-2018-2019-Arquitectura-Computadores/wiki/Simulador-MARS)

# TODO...

- [x] Ejemplo de fibonacci en modo automático: vídeo
- [x] Instrucción bne
- [x] Reset del biestable para visualizar secuencia al terminar programa (que siempre salga la secuencia)
- [x] Ejecución paso a paso con salida en LEDs en orden 7 -> 0
- [x] Detección de alcanzado final de programa
- [x] Instrucción xor
- [x] Componente Mu-0 para usar en nuestros diseños

# Ejemplo

![](https://github.com/Obijuan/MIPS-URJC/raw/master/wiki/MU-0/Intro-02.png)


