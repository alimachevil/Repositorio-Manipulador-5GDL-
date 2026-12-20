<div align="center">
  <img src="axis-assets/banner.png" alt="AXIS Robotics — manipulador de cinco grados de libertad" width="100%" />

  <h1>AXIS | Manipulador robótico 5GDL</h1>
  <p><strong>Diseño, fabricación y control de un brazo robótico de bajo costo mediante cinemática inversa y realimentación angular.</strong></p>

  ![Arduino](https://img.shields.io/badge/Arduino-UNO-00979D?style=for-the-badge&logo=arduino&logoColor=white)
  ![C++](https://img.shields.io/badge/Firmware-C%2B%2B-00599C?style=for-the-badge&logo=cplusplus&logoColor=white)
  ![JavaScript](https://img.shields.io/badge/AXIS-JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
  ![PID](https://img.shields.io/badge/Control-PID-203352?style=for-the-badge)
  ![3D](https://img.shields.io/badge/Fabricación-Impresión%203D-2563EB?style=for-the-badge)

  [Descripción](#-descripción) · [Hardware](#-hardware) · [Montaje](#-montaje) · [Instalación](#-instalación) · [Control PID](#-control-pid) · [Equipo](#-equipo)
</div>

---

## 🤖 Descripción

**AXIS** es una plataforma experimental de robótica desarrollada en la Universidad Nacional Jorge Basadre Grohmann. Integra un manipulador antropomórfico impreso en 3D, cinco grados de libertad y una pinza independiente, con una interfaz web para controlar sus movimientos y estudiar su comportamiento.

El sistema transforma coordenadas cartesianas en movimientos articulares mediante cinemática inversa y utiliza la realimentación de tres servomotores para corregir desviaciones angulares.

| 5 GDL | 6 servomotores | 3 ejes realimentados | 20 ms |
| :---: | :---: | :---: | :---: |
| Posicionamiento y orientación | Incluye pinza | J1, J2 y J3 | Periodo de control PID |

<div align="center">
<img src="axis-assets/prototipo.png" width="65%" alt="Fotografía del prototipo AXIS" />
<br/><sub>Prototipo físico construido por el equipo.</sub>
</div>

### Funcionalidades

- Control individual de articulaciones y apertura de pinza.
- Posicionamiento cartesiano mediante cinemática inversa.
- Representación digital y configuración geométrica del manipulador.
- Captura de poses y ejecución de secuencias.
- Calibración angular y ajuste de ganancias PID.
- Monitoreo de referencia, medición y error; exportación de registros CSV.
- Comunicación USB mediante Web Serial y modo de demostración.

## 🧩 Arquitectura

```mermaid
flowchart TD
    A[Interfaz AXIS] --> B[Cinemática inversa y comandos]
    B -->|USB serial| C[Arduino UNO]
    C --> D[Control PID J1-J3]
    D --> E[PCA9685]
    C --> E
    E --> F[6 servomotores]
    F --> G[Movimiento del manipulador]
    F --> H[Potenciómetros J1-J3]
    H -->|A0-A2| D
```

<div align="center"><img src="axis-assets/flujo-axis.png" width="95%" alt="Flujo de funcionamiento del proyecto" /></div>

## ⚙️ Hardware

| Cantidad | Componente | Función |
| :---: | --- | --- |
| 1 | Arduino UNO | Procesamiento y control |
| 1 | PCA9685 | Generación de PWM para seis servos |
| 3 | MG996R | Base, hombro y codo |
| 3 | SG90 | Muñeca y pinza |
| 3 | Derivaciones de potenciómetros internos | Realimentación angular |
| 1 | Fuente regulada de 5 V | Alimentación externa de servos |
| Según diseño | Piezas PLA, tornillos, bocinas y cables | Estructura y ensamblaje |

### Diseño mecánico

<div align="center"><img src="axis-assets/diseno-cad.png" width="85%" alt="Diseño CAD, articulaciones y piezas del manipulador" /><br/><sub>Diseño CAD y despiece del proyecto.</sub></div>

## 🛠️ Montaje

1. Descargar las piezas de la carpeta `STL FILE` e importarlas al laminador en milímetros.
2. Imprimir en PLA; como punto de partida, usar capa de 0,2 mm, tres perímetros y relleno de 25–40 %, ajustando según encaje y resistencia.
3. Limpiar soportes y comprobar los alojamientos de motores y tornillos.
4. Montar base, hombro, codo, muñeca y pinza en ese orden.
5. Centrar eléctricamente los servos antes de fijar las bocinas. Desconectar la potencia durante la fijación.
6. Guiar los cables dejando holgura suficiente para el movimiento de cada eje.

<div align="center"><img src="axis-assets/montaje.png" width="95%" alt="Secuencia ilustrativa de montaje" /></div>

### Cableado

<div align="center"><img src="axis-assets/cableado.png" width="95%" alt="Esquema funcional de cableado Arduino, PCA9685, servos y sensores" /></div>

| Arduino UNO | Conexión |
| --- | --- |
| 5V | VCC lógico del PCA9685 |
| GND | Tierra común |
| A4 | SDA |
| A5 | SCL |
| A0 / A1 / A2 | Cursor de potenciómetro J1 / J2 / J3 |

| Canal PCA9685 | Actuador |
| :---: | --- |
| 0 | J1 · Base |
| 1 | J2 · Hombro |
| 2 | J3 · Codo |
| 3 | J4 · Muñeca |
| 4 | J5 · Muñeca |
| 5 | Pinza |

> [!WARNING]
> Alimentar V+ del PCA9685 con una fuente externa regulada de 5 V dimensionada para los picos de corriente. No conectar 10 V a los servos ni alimentarlos desde el Arduino. Compartir GND y comprobar polaridad y tensión de los cursores (0–5 V) antes de conectar los sensores.

## 🚀 Instalación

### 1. Obtener el proyecto

```bash
git clone https://github.com/alimachevil/Repositorio-Manipulador-5GDL-.git
cd Repositorio-Manipulador-5GDL-
```

También se puede descargar desde **Code → Download ZIP**.

### 2. Cargar el firmware

- Instalar [Arduino IDE](https://www.arduino.cc/en/software).
- Instalar la biblioteca **Adafruit PWM Servo Driver Library** y sus dependencias desde el gestor de bibliotecas.
- Localizar y abrir `axis_panel_pid_v5.ino`.
- Seleccionar **Arduino UNO**, el puerto USB correspondiente y cargar el programa.
- Cerrar el monitor serie antes de conectar AXIS.

### 3. Abrir AXIS

Abrir `AXIS_Panel_PID_V5.html` en Chrome o Edge de escritorio, con soporte Web Serial. Si el navegador restringe el acceso desde archivos locales, servir la carpeta desde localhost:

```bash
python -m http.server 8000
```

Abrir `http://localhost:8000` y seleccionar el archivo HTML del panel. Conectar el puerto USB a **115200 baudios**, verificar el estado y armar el robot únicamente cuando el área esté libre y el brazo apoyado. Empezar con movimientos pequeños y velocidad baja.

> [!TIP]
> Explorar primero el modo demo sin conectar el hardware. Verificar los sentidos de giro, la geometría, el TCP y los límites antes de ejecutar movimientos cartesianos.

## 📐 Cinemática

La **cinemática directa** obtiene la posición y orientación del efector final a partir de los ángulos articulares. La **cinemática inversa** realiza el proceso contrario: calcula los ángulos necesarios para alcanzar una posición objetivo.

El modelo utiliza parámetros de Denavit–Hartenberg y matrices de transformación homogénea:

$$T_0^5=A_1 A_2 A_3 A_4 A_5$$

El espacio de trabajo está limitado por la geometría, los recorridos articulares y las posibles colisiones. Una posición calculada no equivale a una medición física de la punta.

## 🎯 Control PID

El controlador compara el ángulo solicitado con la lectura calibrada del potenciómetro y aplica una corrección a la orden del servo.

$$e(t)=\theta_{ref}(t)-\theta_{med}(t)$$

$$u(t)=K_p e(t)+K_i\int_0^t e(s)\,ds+K_d\frac{de(t)}{dt}$$

| Parámetro V5 | Valor nominal inicial |
| --- | --- |
| Kp / Ki / Kd | 0,35 / 0,05 / 0,01 |
| Periodo | 20 ms |
| Corrección máxima | ±5° |
| Banda muerta | 0,5° |
| Frecuencia PWM | 50 Hz |

Las ganancias almacenadas en EEPROM pueden sustituir los valores iniciales.

<div align="center"><img src="axis-assets/pid-fisico.png" width="38%" alt="Implementación física de realimentación en servomotor" /><br/><sub>Implementación física de la realimentación angular.</sub></div>

### Calibración

1. Verificar la señal de los tres cursores y la tierra común.
2. Ejecutar la calibración automática desde AXIS con el brazo libre de obstáculos y apoyado.
3. Contrastar los ángulos con un transportador; realizar calibración de dos puntos si es necesario.
4. Activar el PID en un eje calibrado y probar desplazamientos pequeños.
5. Registrar referencia, medición y error antes y después de activar el controlador.

<div align="center"><img src="axis-assets/calibracion.png" width="95%" alt="Guía visual de centrado, medición y control" /></div>

## 📊 Resultados y alcance

- Construcción de un prototipo físico de cinco grados de libertad mediante impresión 3D.
- Implementación de posicionamiento cartesiano mediante cinemática inversa.
- Integración de realimentación angular y control PID en tres servomotores.
- Desarrollo de AXIS como interfaz de control y monitoreo.

Para evaluar cuantitativamente el desempeño, registrar el error angular y cartesiano en pruebas repetidas, con y sin PID. No se atribuyen valores de precisión no medidos.

## 📚 Documentación y referencias

- [Manual ilustrado de montaje y operación](axis-assets/Manual_AXIS_5GDL.docx) 
- [Robot de referencia: 4-Degree-of-freedom-Robotic-arm](https://github.com/Prathviraj-mv/4-Degree-of-freedom-Robotic-arm/tree/main)
- [Biblioteca Adafruit PWM Servo Driver](https://github.com/adafruit/Adafruit-PWM-Servo-Driver-Library)
- [Documentación Web Serial](https://developer.mozilla.org/en-US/docs/Web/API/Web_Serial_API)

## 👥 Equipo

| Integrantes |
| --- |
| Luis Miguel Roque Huacca |
| Alexis Daniel Limache Villegas |
| Karina Geovana Ticona Paye |
| César Alexander Mamani Ylasaca |

**Universidad Nacional Jorge Basadre Grohmann** · Escuela Profesional de Ingeniería en Informática y Sistemas · Curso de Robótica · Tacna, Perú · 2026.

Las fotografías y diseños CAD proceden del póster del equipo; los diagramas de montaje, cableado y calibración son ilustraciones técnicas complementarias.

---
<div align="center">
  <strong>AXIS ROBOTICS</strong><br/>
  <sub>De las coordenadas al movimiento.</sub><br/><br/>
  Si te interesa el proyecto, puedes apoyarlo con una ⭐ en GitHub.
</div>
