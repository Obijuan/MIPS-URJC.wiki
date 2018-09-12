# Especificaciones

* Compatible con el formato de instrucciones del MIPS R3000
* Memoria de programa de 8 palabras (puede tener más, pero en MU-0 se fija a 8 para fines didácticos)
* Contador de programa de 3 bits, para direccionar esta memoria
* Instrucciones: NOP, BREAK, ADD, ADDIU, SUB, LW, SW, AND, OR, BEQ, J
* 4 registros de 8 bits: $0, $1, $2, $3
* Ejecución de instrucciones paso a paso
* Selección del registro a visualizar en los LEDs
* Selección del modo de depuración: PC / Registros
* Compatible con el simulador MARS