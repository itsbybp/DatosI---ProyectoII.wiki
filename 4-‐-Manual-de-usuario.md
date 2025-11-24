# MANUAL DE USUARIO

## Sistema de Gestión de Árbol Genealógico con Visualización Geográfica

**Versión:** 1.0  
**Fecha:** Noviembre 2025  
**Proyecto:** DatosI - ProyectoII

---

## 1. INTERFAZ PRINCIPAL

### 1.1 Componentes de la Pantalla Principal

[[imagenes/imagen1.png]]

La interfaz principal se divide en dos secciones:

**Panel Lateral Izquierdo (Control)**

[[imagenes/imagen2.png]]

Este panel contiene los botones principales de navegación:

1. **Agregar Persona** (Verde)
   - Función: Registrar un nuevo miembro familiar

2. **Eliminar Persona** (Rojo)
   - Función: Eliminar un miembro del árbol

3. **Marcar Fallecido** (Gris)
   - Función: Registrar el fallecimiento de una persona

4. **Ver Árbol Familiar** (Azul)
   - Función: Visualizar el árbol genealógico

5. **Estadísticas** (Morado)
   - Función: Ver estadísticas de distancias

**Información mostrada:**
- Título: "ÁRBOL GENEALÓGICO"
- Contador: "Cargados: X miembros"

**Panel Central (Mapa Interactivo)**

[[imagenes/imagen1.png]]

El mapa muestra:
- Fotografías circulares de cada miembro familiar
- Ubicaciones geográficas precisas
- Indicador visual de estado (vivo/fallecido)
- Información emergente al hacer clic

### 5.2 Interacciones con el Mapa

**Zoom del Mapa:**
- **Rueda del mouse**: Acercar/alejar
- **Botones +/-**: Zoom manual
- Las fotografías se redimensionan automáticamente según el nivel de zoom

**Al hacer clic sobre una persona:**
- Se trazan líneas hacia todos los demás miembros
- Las líneas muestran la distancia en kilómetros
- Un segundo clic oculta las líneas

---

## 6. FUNCIONALIDADES

### 6.1 AGREGAR PERSONA

Esta función permite registrar un nuevo miembro en el árbol genealógico.

#### 6.1.1 Acceso a la Función

[[imagenes/imagen4.png]]

1. En la pantalla principal, haga clic en el botón **"➕ Agregar Persona"**
2. Se abrirá el formulario de registro

#### 6.1.2 Formulario de Registro

[[imagenes/imagen4.png]]

El formulario contiene las siguientes secciones:

**Información Personal**

**Campos obligatorios (*):**

1. **Primer Nombre***
   - Ingrese el primer nombre de la persona
   - Ejemplo: "Juan"

2. **Segundo Nombre**
   - Campo opcional
   - Ejemplo: "Carlos"

3. **Primer Apellido***
   - Ingrese el primer apellido
   - Ejemplo: "Pérez"

4. **Segundo Apellido***
   - Ingrese el segundo apellido
   - Ejemplo: "González"

5. **Cédula***
   - Número de identificación único
   - Formato: Solo números
   - Ejemplo: "2-0883-0234"

6. **Fecha de Nacimiento**

[[imagenes/Imagen5.png]]

- Use el selector de fechas
- No puede ser posterior a hoy

**Fotografía**

[[imagenes/Imagen6.png]]

[[imagenes/Imagen7.png]]

[[imagenes/imagen8.png]]

7. **Foto***
   - Haga clic en "Seleccionar Foto"
   - Seleccione una imagen del equipo
   - Formatos aceptados: JPG, PNG, BMP, GIF
   - La foto se guardará en la carpeta "Images"

**Ubicación Geográfica**

[[imagenes/imagen9.png]]

8. **Dirección***
   - Ingrese la dirección completa
   - Ejemplo: "San José, Costa Rica"

9. **Latitud***
   - Coordenada latitud
   - Se puede ingresar manualmente o seleccionar en el mapa
   - Ejemplo: 9.9281

10. **Longitud***
    - Coordenada longitud
    - Se puede ingresar manualmente o seleccionar en el mapa
    - Ejemplo: -84.0907

**Uso del Mapa Integrado:**

Haga clic sobre el mapa para seleccionar ubicación
- Las coordenadas se actualizan automáticamente
- Aparece un marcador rojo en la posición seleccionada

**Relaciones Familiares**

[[imagenes/imagen10.png]]

**Padre/Madre 1**
- Seleccione el primer padre de la lista
- Campo opcional

11. **Padre/Madre 2**
    - Seleccione el segundo padre de la lista
    - Campo opcional

12. **Cónyuge**
    - Seleccione la pareja de la lista
    - Campo opcional

#### 6.1.3 Validaciones

El sistema verifica automáticamente:

✓ Que todos los campos obligatorios estén completos  
✓ Que la cédula sea única (no duplicada)  
✓ Que las coordenadas sean válidas  
✓ Que se haya seleccionado una fotografía

**Ejemplo:**

[[imagenes/imagen11.png]]

#### 6.1.4 Guardar el Registro

[[imagenes/imagen12.png]]

**Botón "Guardar"** (Azul)
- Valida todos los datos
- Guarda la persona en el sistema
- Actualiza el archivo JSON
- Copia la foto a la carpeta Images
- Cierra el formulario

**Botón "Cancelar"** (Gris)
- Descarta todos los cambios
- Cierra el formulario sin guardar

[[imagenes/imagen13.png]]

---

### 6.2 VISUALIZAR ÁRBOL GENEALÓGICO

Esta función muestra una representación visual del árbol familiar con todas las relaciones.

#### 6.2.1 Acceso al Árbol

[[imagenes/imagen1.png]]

1. Haga clic en **"🌳 Ver Árbol Familiar"** en el panel lateral
2. Se abrirá una nueva ventana con el árbol completo

#### 6.2.2 Componentes del Árbol

[[imagenes/imagen14.png]]

El árbol genealógico muestra:

**Elementos Visuales**

[[imagenes/imagen15.png]]

1. **Burbujas circulares**
   - Fotografía del miembro familiar
   - Nombre completo debajo
   - Estado vital (verde = vivo, rojo = fallecido)

2. **Líneas de conexión**
   - **Líneas grises**: Relación padre-hijo
   - **Líneas rojas**: Relación conyugal

[[imagenes/imagen16.png]]

3. **Organización por generaciones**
   - Generación 0 (raíces): Arriba
   - Generaciones descendientes: Hacia abajo
   - Parejas: Ubicadas juntas horizontalmente

#### 6.2.3 Navegación en el Árbol

**Control de Zoom**
- **Rueda del mouse**: Zoom in/out

**Desplazamiento**
- **Clic izquierdo + arrastrar**: Mover el árbol
- **Clic derecho + arrastrar**: Mover el árbol
- **Clic central + arrastrar**: Mover el árbol

**Selección de Persona**

[[imagenes/imagen17.png]]

Al hacer clic sobre una burbuja:

1. Se abre el panel lateral derecho

2. Muestra información completa:
   - Fotografía grande
   - Nombre completo
   - Cédula
   - Fecha de nacimiento
   - Edad
   - Dirección completa
   - Coordenadas geográficas

3. **Relaciones familiares:**
   - Padres
   - Cónyuges
   - Hijos

---

### 6.3 ELIMINAR PERSONA

Esta función permite eliminar permanentemente a un miembro del árbol genealógico.

⚠️ **ADVERTENCIA**: Esta acción es irreversible

#### 6.3.1 Acceso a la Función

[[imagenes/imagen1.png]]

1. Haga clic en **"🗑️ Eliminar Persona"**
2. Se abrirá el formulario de eliminación

[[imagenes/imagen18.png]]

#### 6.3.2 Proceso de Eliminación

**Paso 1: Seleccionar Persona**

1. En el menú desplegable, seleccione la persona a eliminar
2. Las personas se muestran con:
   - ✓ (viva) o ✝ (fallecida)
   - Nombre completo
   - Cédula
   - Edad

**Paso 2: Revisar Información**

[[imagenes/imagen19.png]]

Una vez seleccionada, se muestra:
- Nombre completo
- Cédula
- Edad
- Dirección
- Número de relaciones familiares

**Paso 3: Advertencias del Sistema**

El sistema muestra una advertencia clara:

⚠️ ADVERTENCIA: Esta acción no se puede deshacer.

Al eliminar esta persona también se eliminarán:
• Todas sus relaciones familiares
• Referencias en otros miembros del árbol

**Paso 4: Confirmación**

1. Haga clic en "🗑️ Eliminar Persona"

2. Aparece primera confirmación:

¿Está completamente seguro de que desea eliminar a:

👤 [Nombre Completo]  
🆔 [Cédula]

Esta acción eliminará permanentemente a esta persona y todas sus relaciones.

⚠️ ESTA ACCIÓN NO SE PUEDE DESHACER ⚠️

3. Si confirma, aparece segunda verificación:

¿Realmente desea continuar con la eliminación de [Nombre]?

#### 6.3.3 Resultado de la Eliminación

Si confirma ambas veces:
- La persona se elimina del sistema
- Se eliminan todas sus relaciones
- Se elimina su fotografía de la carpeta Images
- Se actualiza el archivo JSON
- Se muestra mensaje de confirmación

---

### 6.4 MARCAR COMO FALLECIDO

Esta función permite registrar el fallecimiento de una persona viva en el sistema.

#### 6.4.1 Acceso a la Función

[[imagenes/imagen20.png]]

1. Haga clic en **"💀 Marcar Fallecido"**
2. Se abrirá el formulario correspondiente

#### 6.4.2 Formulario de Registro de Defunción

[[imagenes/imagen21.png]]

**Paso 1: Seleccionar Persona Viva**

El menú desplegable muestra solo personas vivas

1. Formato: [Nombre] ([Cédula]) - [Edad] años

**Paso 2: Ingresar Fecha de Defunción**

1. Use el calendario para seleccionar la fecha

2. **Validaciones automáticas:**
   - No puede ser anterior a la fecha de nacimiento
   - No puede ser posterior a hoy
   - Debe ser posterior a la fecha de nacimiento

#### 6.4.3 Guardar el Cambio

1. Haga clic en "Guardar"

2. Aparece confirmación:

¿Está seguro de marcar a [Nombre] como fallecido(a)?

3. Si confirma:
   - Se actualiza el estado de la persona
   - Se guarda la fecha de defunción
   - Se recalcula la edad al momento del fallecimiento
   - Se actualiza el archivo JSON

#### 6.4.4 Efectos en el Sistema

Después de marcar como fallecido:

**En el Mapa:**
- La fotografía aparece con opacidad reducida
- Borde de color gris

**En el Árbol Genealógico:**
- Burbuja con opacidad reducida
- Símbolo † junto al nombre

**En Información:**
- Muestra † seguido de la edad al fallecer
- Muestra fecha de defunción

---

### 6.5 ESTADÍSTICAS DE DISTANCIAS

Esta función calcula y muestra estadísticas geográficas entre los miembros familiares.

#### 6.5.1 Acceso a las Estadísticas

[[imagenes/imagen22.png]]

1. Haga clic en **"📊 Estadísticas"**
2. Se abrirá una ventana con los cálculos

#### 6.5.2 Información Mostrada

[[imagenes/imagen23.png]]

La ventana muestra tres secciones principales:

**1. Familiares Más Distantes**

Muestra:
- Nombre completo de ambas personas
- Direcciones de cada uno
- Distancia en kilómetros entre ellos
- Representación visual con flecha ↕

**2. Familiares Más Cercanos**

Muestra:
- Nombre completo de ambas personas
- Direcciones de cada uno
- Distancia en kilómetros entre ellos
- Representación visual con flecha ↕

**3. Distancia Promedio**

Muestra:
- Distancia promedio entre todos los miembros
- Calculada considerando todas las combinaciones posibles

---

### 6.6 VISUALIZACIÓN EN MAPA

El mapa interactivo es la vista principal de la aplicación.

#### 6.6.1 Características del Mapa

[[imagenes/imagen24.png]]

**Elementos Visuales**

1. **Fotografías Circulares**
   - Representan a cada miembro familiar
   - Tamaño dinámico según el zoom
   - Borde blanco para vivos, gris para fallecidos

2. **Indicadores de Estado**
   - Opacidad completa: Persona viva
   - Opacidad 50%: Persona fallecida

**Cálculo de Distancias Interactivo**

[[imagenes/imagen25.png]]

**Cómo usar:**

1. Haga clic sobre una fotografía
2. Se trazan líneas a todas las demás personas
3. Cada línea muestra la distancia en km
4. Haga clic nuevamente para ocultar las líneas

#### 6.6.3 Controles de Navegación

**Zoom**
- **Rueda del mouse**: Scroll up = zoom in, scroll down = zoom out
- **Doble clic**: Zoom in centrado en el punto

**Desplazamiento**
- **Arrastrar**: Clic sostenido + movimiento del mouse

---

## FIN DEL MANUAL DE USUARIO

*Última actualización: Noviembre 2025*