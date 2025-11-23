# MANUAL DE USUARIO
## Sistema de Gestión de Árbol Genealógico con Visualización Geográfica

**Versión:** 1.0  
**Fecha:** Noviembre 2025  
**Proyecto:** DatosI - ProyectoII

---

## 1. INTERFAZ PRINCIPAL

La interfaz principal se divide en dos secciones: el Panel Lateral Izquierdo y el Panel Central.

![Pantalla Principal Completa](imagenes/imagen1.png)

### 1.1 Panel Lateral Izquierdo (Control)
Este panel contiene los botones principales de navegación.

![Panel Lateral de Control](imagenes/imagen2.png)

| Botón | Color | Función |
| :--- | :--- | :--- |
| **Agregar Persona** | Verde | Registrar un nuevo miembro familiar. |
| **Eliminar Persona** | Rojo | Eliminar un miembro del árbol. |
| **Marcar Fallecido** | Gris | Registrar el fallecimiento de una persona. |
| **Ver Árbol Familiar** | Azul | Visualizar el árbol genealógico. |
| **Estadísticas** | Morado | Ver estadísticas de distancias. |

También muestra el contador de miembros cargados.

### 1.2 Panel Central (Mapa Interactivo)
El mapa muestra las ubicaciones geográficas y fotografías de cada miembro.

![Vista del Mapa Interactivo](imagenes/imagen3.png)

* **Visualización:** Fotografías circulares redimensionables con el zoom.
* **Interacción:** Al hacer clic en una persona, se trazan líneas de distancia hacia los demás.

---

## 2. FUNCIONALIDADES

### 2.1 AGREGAR PERSONA
Permite registrar un nuevo miembro en el árbol genealógico.

**Acceso:** Haga clic en el botón **"➕ Agregar Persona"** en el panel lateral.

![Botón Agregar Persona](imagenes/imagen4.png)

**Formulario de Registro:**
Se abrirá el formulario donde debe ingresar la información personal.

![Formulario de Registro Vacio](imagenes/imagen5.png)

**Detalles del llenado:**
* **Fechas:** Use el selector de fechas (no puede ser posterior a hoy).
  
  ![Selector de Fecha](imagenes/imagen6.png)

* **Fotografía:** Seleccione una imagen del equipo (formatos JPG, PNG, etc.).
  
  ![Selección de Fotografía](imagenes/imagen7.png)

* **Ubicación:** Haga clic en el mapa para capturar las coordenadas automáticamente.
  
  ![Selección de Coordenadas en Mapa](imagenes/imagen8.png)

**Validación y Guardado:**
El sistema validará que los campos obligatorios estén completos y la cédula sea única.

![Mensaje de Error de Validación](imagenes/imagen9.png)

Botones de acción:
![Botones Guardar y Cancelar](imagenes/imagen10.png)

Al finalizar con éxito, verá el mensaje de confirmación:
![Mensaje de Éxito](imagenes/imagen11.png)

### 2.2 VISUALIZAR ÁRBOL GENEALÓGICO
Muestra la representación visual de todas las relaciones.

**Acceso:** Haga clic en **"🌳 Ver Árbol Familiar"**.

![Acceso al Árbol](imagenes/imagen12.png)

**Vista del Árbol:**
Se abrirá una nueva ventana con la jerarquía completa.

![Vista del Árbol Completo](imagenes/imagen13.png)

**Elementos:**
* **Burbujas:** Foto y estado vital (Verde=Vivo, Rojo=Fallecido).
* **Líneas:** Grises para padres-hijos, rojas para cónyuges.

![Detalle de Nodos](imagenes/imagen14.png)
![Estructura de Generaciones](imagenes/imagen15.png)

**Panel de Información:**
Al hacer clic en una burbuja, se despliega el panel lateral con datos completos y parientes.

![Panel de Detalles de Persona](imagenes/imagen16.png)

### 2.3 ELIMINAR PERSONA
Función para eliminar permanentemente a un miembro.

**Acceso:** Botón **"🗑️ Eliminar Persona"**.

![Acceso Eliminar](imagenes/imagen17.png)

**Proceso:**
1. Seleccione a la persona de la lista desplegable.

![Lista de Selección para Eliminar](imagenes/imagen18.png)

2. El sistema mostrará una advertencia crítica sobre la eliminación de relaciones.

![Advertencia de Eliminación](imagenes/imagen19.png)

### 2.4 MARCAR COMO FALLECIDO
Registra el fallecimiento de una persona viva.

**Acceso:** Botón **"💀 Marcar Fallecido"**.

![Botón Marcar Fallecido](imagenes/imagen20.png)

**Formulario:**
Seleccione una persona viva e ingrese la fecha de defunción.

![Formulario de Defunción](imagenes/imagen21.png)

### 2.5 ESTADÍSTICAS
Muestra cálculos de distancias geográficas.

**Acceso:** Botón **"📊 Estadísticas"**.

![Botón Estadísticas](imagenes/imagen22.png)

**Resultados:**
Se visualizan los familiares más distantes, más cercanos y el promedio general.

![Ventana de Estadísticas](imagenes/imagen23.png)

### 2.6 MAPA INTERACTIVO
Visualización geográfica detallada.

**Elementos:**
Fotografías sobre el mapa geográfico.

![Pines en el Mapa](imagenes/imagen24.png)

**Distancias:**
Al hacer clic en una foto, se visualizan las líneas de conexión y distancia en km.

![Líneas de Distancia](imagenes/imagen25.png)

---
*Fin del Manual de Usuario - Actualizado: Noviembre 2025*