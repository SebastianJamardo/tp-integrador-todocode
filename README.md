![header](https://capsule-render.vercel.app/api?type=waving&color=gradient&height=200&section=header&text=Sorteador%20de%20Supermercado&fontSize=50&fontAlignY=35&desc=Proyecto%20final%20%7C%20Java%20Swing&descAlignY=55&descSize=20)

<p align="center">
  <img src="https://img.shields.io/badge/Java-24-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white" alt="Java 24" />
  <img src="https://img.shields.io/badge/Java_Swing-GUI-5382A1?style=for-the-badge&logo=openjdk&logoColor=white" alt="Java Swing" />
  <img src="https://img.shields.io/badge/NetBeans-1B6AC6?style=for-the-badge&logo=apachenetbeanside&logoColor=white" alt="NetBeans" />
  <img src="https://img.shields.io/badge/Estado-Terminado-brightgreen?style=for-the-badge" alt="Estado" />
</p>

# 🎟️ Sorteador de Supermercado

> Aplicación de escritorio en **Java Swing** que genera los códigos ganadores del sorteo mensual de un supermercado entre sus clientes.

📚 **Proyecto final del curso de Java de TodoCode.** Está basado en el [tutorial de la academia](https://youtu.be/GB2gbKMvdUk). En la sección [Qué agregué](#-qué-agregué-sobre-el-tutorial) detallo lo que sumé por mi cuenta.

---

## 📸 Capturas

<p align="center">
  <img src="capturas/principal.png" alt="Pantalla principal" width="48%" />
  <img src="capturas/sorteo.png" alt="Sorteo realizado" width="48%" />
</p>

---

## ⚙️ Cómo funciona

1. Elegís el **mes** del sorteo en el desplegable.
2. Escribís **cuántos ganadores** querés.
3. Presionás **Sortear** y la tabla se llena con la posición y el código de cada ganador.
4. Con **Limpiar** vaciás la tabla y el formulario para empezar de nuevo.

### 🔢 Anatomía del código ganador (8 dígitos)

| Parte | Dígitos | Cómo se genera |
|-------|---------|----------------|
| **Día** | 2 | Aleatorio, respetando el máximo real del mes (28 en febrero, 30 en abril, junio, septiembre y noviembre, 31 en el resto) |
| **Mes** | 2 | El seleccionado en el desplegable |
| **Ticket** | 4 | Aleatorio entre 1 y 9999, completado con ceros a la izquierda (5 pasa a ser `0005`) |

**Ejemplo:** día 07, mes 09, ticket 42 → `07090042`

---

## 💡 Qué agregué sobre el tutorial

**Validación de códigos repetidos.** Antes de insertar cada ganador, el programa revisa los ya cargados en la tabla. Si el código ya salió, descarta ese resultado, se queda en el mismo puesto y vuelve a sortear hasta obtener uno distinto y válido.

---

## 🛠️ Tecnologías

- **Java 24**
- **Java Swing:** `JComboBox`, `JTextField`, `JTable` con `DefaultTableModel`
- **NetBeans** (proyecto Ant)

---

## 🏗️ Estructura

| Paquete | Contenido |
|---------|-----------|
| `igu` | Ventana principal |
| `logica` | Clase de arranque del programa |
| `persistencia` | Sin implementar (el programa no guarda datos) |
| `img` | Íconos de la interfaz |

---

## 🚀 Cómo ejecutarlo

1. Clonar el repositorio.
2. Abrir NetBeans: **File → Open Project** y elegir la carpeta `TPintegrador`.
3. Ejecutar con **Run Project (F6)**.

Requiere un **JDK 24** (con el que fue desarrollado).

---

## ⚠️ Limitaciones conocidas

- No guarda los resultados: al cerrar el programa, el sorteo se pierde.
- No valida la cantidad de ganadores: con letras o números negativos, el botón Sortear no hace nada y no se muestra ningún aviso.
- Con cantidades muy grandes, el sorteo tarda bastante, porque cada código nuevo se compara contra todos los ya cargados.

---

## 🙏 Créditos

- Proyecto base: tutorial de **TodoCode**.
- Los íconos fueron tomados de internet y no son de mi autoría.

---

## 📫 Autor

**Sebastián Jamardo**, Backend Developer en formación | Java

[![GitHub](https://img.shields.io/badge/GitHub-100000?style=for-the-badge&logo=github&logoColor=white)](https://github.com/SebastianJamardo)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/sebastianjamardo/)

![footer](https://capsule-render.vercel.app/api?type=waving&color=gradient&height=100&section=footer)
