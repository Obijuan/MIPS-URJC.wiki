# Especificaciones

* Memoria de programa de 8 palabras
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

