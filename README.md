# Generador de números pseudoaleatorios en FPGA

> Dado digital en VHDL basado en un registro LFSR de Galois de 16 bits.

| Materia o contexto | Año | Equipo | Plataforma |
|---|---|---|---|
| Sistemas Digitales 1 | 2024 | 2 personas | FPGA |

<p align="center">
  <img src="media/fpga-display.jpg" alt="Resultado del dado digital en la FPGA" width="480">
</p>

## Descripción

El diseño genera números pseudoaleatorios del 1 al 6 y los muestra en un display de 7 segmentos. La secuencia se obtiene con un registro de desplazamiento con retroalimentación lineal, una estructura de baja complejidad y fácil de sintetizar en hardware.

## Características principales

- LFSR de Galois de 16 bits con retroalimentación XOR.
- Máquina de cuatro estados controlada por `run`, `stop` y `reset`.
- Divisor de frecuencia para actualizar el valor a un ritmo visible.
- Decodificador para display de 7 segmentos.
- Test bench para la verificación funcional.

## Arquitectura

```mermaid
flowchart LR
    BTN[run / stop / reset] --> FSM[Máquina de estados]
    CLK[Reloj] --> DIV[Divisor de frecuencia]
    FSM -->|Habilitación| LFSR[LFSR de Galois de 16 bits]
    DIV --> LFSR
    LFSR -->|3 bits| DEC[Decodificador]
    DEC --> DISP[Display de 7 segmentos]
```

## Tecnologías

| Área | Herramientas |
|---|---|
| Diseño digital | VHDL |
| Verificación | Test bench, simulación funcional |
| Hardware | FPGA con display de 7 segmentos |

## Estructura del repositorio

```text
fpga-random-number-generator/
├── src/random_generator.vhd
├── simulation/random_generator_tb.vhd
├── docs/Project_Report.pdf
└── media/
```

## Puesta en marcha

1. Crear un proyecto en el entorno de la FPGA y agregar `src/random_generator.vhd`.
2. Simular el diseño con `simulation/random_generator_tb.vhd`.
3. Asignar los pines de reloj, botones y display según la placa, y programar la FPGA.

## Resultados

La simulación confirmó la secuencia esperada y la FPGA mostró distintos valores pseudoaleatorios en el display.

<p align="center">
  <img src="media/test-bench.jpg" alt="Simulación del test bench" width="640">
</p>

## Documentación

- [Informe completo del proyecto (PDF)](docs/Project_Report.pdf)

## Autores

- Victor Gabriel Curiel Gonzalez
- Ximena Lujan Quenhan Riveros

Ingeniería Mecatrónica, Facultad de Ingeniería, Universidad Nacional de Asunción (FIUNA).

## Licencia

Distribuido bajo la licencia [MIT](LICENSE).
