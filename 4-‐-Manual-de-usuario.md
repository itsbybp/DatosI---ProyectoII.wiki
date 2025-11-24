# MANUAL DE USUARIO
## Sistema de Gestión de Árbol Genealógico con Visualización Geográfica

**Versión:** 1.0  
**Fecha:** Noviembre 2025  
**Proyecto:** DatosI - ProyectoII

---

## 1. INTERFAZ PRINCIPAL

La interfaz principal se divide en dos secciones: el Panel Lateral Izquierdo y el Panel Central.

[[imagenes/imagen1.png|Pantalla Principal Completa]]

### 1.1 Panel Lateral Izquierdo (Control)
Este panel contiene los botones principales de navegación.

[[imagenes/imagen2.png|Panel Lateral de Control]]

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

[[imagenes/imagen3.png|Vista del Mapa Interactivo]]

* **Visualización:** Fotografías circulares redimensionables con el zoom.
* **Interacción:** Al hacer clic en una persona, se trazan líneas de distancia hacia los demás.

---

## 2. FUNCIONALIDADES

### 2.1 AGREGAR PERSONA
Permite registrar un nuevo miembro en el árbol genealógico.

**Acceso:** Haga clic en el botón **"➕ Agregar Persona"** en el panel lateral.

[[imagenes/imagen4.png|Botón Agregar Persona]]

**Formulario de Registro:**
Se abrirá el formulario donde debe ingresar la información personal.

[[imagenes/imagen5.png|Formulario de Registro Vacio]]

**Detalles del llenado:**
* **Fechas:** Use el selector de fechas (no puede ser posterior a hoy).
  
  [[imagenes/imagen6.png|Selector de Fecha]]

* **Fotografía:** Seleccione una imagen del equipo (formatos JPG, PNG, etc.).
  
  [[imagenes/imagen7.png|Selección de Fotografía]]

* **Ubicación:** Haga clic en el mapa para capturar las coordenadas automáticamente.
  
  [[imagenes/imagen8.png|Selección de Coordenadas en Mapa]]

**Validación y Guardado:**
El sistema validará que los campos obligatorios estén completos y la cédula sea única.

[[imagenes/imagen9.png|Mensaje de Error de Validación]]

Botones de acción:

[[imagenes/imagen10.png|Botones Guardar y Cancelar]]

Al finalizar con éxito, verá el mensaje de confirmación:

[[imagenes/imagen11.png|Mensaje de Éxito]]

### 2.2 VISUALIZAR ÁRBOL GENEALÓGICO
Muestra la representación visual de todas las relaciones.

**Acceso:** Haga clic en **"🌳 Ver Árbol Familiar"**.

[[imagenes/imagen12.png|Acceso al Árbol]]

**Vista del Árbol:**
Se abrirá una nueva ventana con la jerarquía completa.

[[imagenes/imagen13.png|Vista del Árbol Completo]]

**Elementos:**
* **Burbujas:** Foto y estado vital (Verde=Vivo, Rojo=Fallecido).
* **Líneas:** Grises para padres-hijos, rojas para cónyuges.

[[imagenes/imagen14.png|Detalle de Nodos]]

[[imagenes/imagen15.png|Estructura de Generaciones]]

**Panel de Información:**
Al hacer clic en una burbuja, se despliega el panel lateral con datos completos y parientes.

[[imagenes/imagen16.png|Panel de Detalles de Persona]]

### 2.3 ELIMINAR PERSONA
Función para eliminar permanentemente a un miembro.

**Acceso:** Botón **"🗑️ Eliminar Persona"**.

[[imagenes/imagen17.png|Acceso Eliminar]]

**Proceso:**
1. Seleccione a la persona de la lista desplegable.

[[imagenes/imagen18.png|Lista de Selección para Eliminar]]

2. El sistema mostrará una advertencia crítica sobre la eliminación de relaciones.

[[imagenes/imagen19.png|Advertencia de Eliminación]]

### 2.4 MARCAR COMO FALLECIDO
Registra el fallecimiento de una persona viva.

**Acceso:** Botón **"💀 Marcar Fallecido"**.

[[imagenes/imagen20.png|Botón Marcar Fallecido]]

**Formulario:**
Seleccione una persona viva e ingrese la fecha de defunción.

[[imagenes/imagen21.png|Formulario de Defunción]]

### 2.5 ESTADÍSTICAS
Muestra cálculos de distancias geográficas.

**Acceso:** Botón **"📊 Estadísticas"**.

[[imagenes/imagen22.png|Botón Estadísticas]]

**Resultados:**
Se visualizan los familiares más distantes, más cercanos y el promedio general.

[[imagenes/imagen23.png|Ventana de Estadísticas]]

### 2.6 MAPA INTERACTIVO
Visualización geográfica detallada.

**Elementos:**
Fotografías sobre el mapa geográfico.

[[imagenes/imagen24.png|Pines en el Mapa]]

**Distancias:**
Al hacer clic en una foto, se visualizan las líneas de conexión y distancia en km.

[[imagenes/imagen25.png|Líneas de Distancia]]

---
*Fin del Manual de Usuario - Actualizado: Noviembre 2025*