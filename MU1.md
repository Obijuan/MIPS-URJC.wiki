# Especificaciones

* Memoria de programa de 4 palabras
* Instrucciones:
  * NOP
  * ori $1, $0, 0xFF --> Limitada. Equivalente a un li.b. El registro de origen sólo puede ser $0
* Un único registro R1 de 8 bits
* El registro R1 se muestra por los LEDs
* Pulsador para seleccionar entre ver el PC / R1 (para depuración)
* Detección de instrucción incorrecta
* Detección de programa finalizado

# Instrucciones

![](https://github.com/Obijuan/MIPS-URJC/raw/master/wiki/MU-1/Instrucciones-I.png)

# Notas
```asm
ori $1, $0, 0xff
```
* Instrucción en código máquina: **340100FF**
* Instrucción en binario:  001101 00000 00001 0000 0000 1111 1111
  * Opcode: 001101
  * rs: 00000.  Registro 0
  * rt: 00001.  Registro 1
  * Inm: 0xFF
