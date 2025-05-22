# 🚩 Sistema de Reportes

El Sistema de Reportes de NeonCommunity te permite informar sobre comportamientos inapropiados o infracciones de las normas por parte de otros jugadores. Tu colaboración es fundamental para mantener un entorno de juego seguro y agradable para todos.

---

## 🌐 Acceso al Sistema de Reportes

### **📍 Formas de Acceder**
- **Desde el menú SCP:SL** → "Reportar"
- **URL directa**: `https://panel.neoncommunity.eu/scpsl/report`
- **Desde perfil de otro jugador** → Botón "Reportar"
- **Desde infracciones** → "Crear nuevo reporte"

### **🔐 Requisitos**
- **Estar autenticado** en el panel
- **No superar el límite** de reportes activos
- **Tener evidencias válidas** del incidente

---

## 📊 Estados del Sistema

El sistema puede mostrar **3 estados diferentes** según tu situación:

### **🚫 Límite de Reportes Alcanzado**

#### **📋 Cuándo aparece:**
- Tienes **máximo de reportes activos** permitidos
- Configuración actual: **máximo por usuario** definido por administradores
- Tus reportes están **pendientes de revisión**

#### **💡 Información mostrada:**
- **Número exacto** de reportes activos vs. límite máximo
- **Lista de reportes pendientes** con:
  - Jugador reportado
  - Fecha y hora del reporte
  - Estado actual

#### **⏳ Qué hacer:**
- **Esperar** a que staff procese tus reportes actuales
- **No puedes crear** nuevos reportes hasta que se resuelvan
- **Los reportes se procesan** por orden de llegada

### **✅ Reporte Enviado Correctamente**

#### **🎉 Confirmación de éxito:**
- **Mensaje de confirmación** con detalles del reporte
- **Resumen completo** de la información enviada:
  - **Jugador reportado** → Nombre/ID
  - **Motivo** → Razón seleccionada o personalizada
  - **Fecha y hora** → Del incidente reportado
  - **Servidor** → Donde ocurrió el problema

#### **🔄 Opciones disponibles:**
- **"Crear nuevo reporte"** → Volver al formulario
- **Navegación libre** → Continuar usando el panel

### **📝 Formulario de Reporte**

Estado principal donde puedes crear un nuevo reporte.

---

## 📝 Formulario de Reporte

### **🔍 Buscar Jugador**

#### **🎯 Campo de Autocompletado**
- **Búsqueda en tiempo real** mientras escribes
- **Múltiples criterios** de búsqueda:
  - **ID del panel** (número único)
  - **Nombre en el juego** (nickname)
  - **UserGameID** (ID interno del juego)

#### **💡 Cómo buscar:**
1. **Escribe** cualquier parte del nombre o ID
2. **Aparecen sugerencias** automáticamente
3. **Selecciona** al jugador correcto de la lista
4. **Formato**: `ID - Nombre - UserGameID`

#### **⚠️ Restricciones:**
- **No puedes reportarte** a ti mismo
- **Debe existir** en la base de datos del sistema
- **Campo obligatorio** para continuar

### **📋 Motivo del Reporte**

#### **🎯 Razones Predefinidas**
Selecciona entre las opciones disponibles:
- **Freekill** (solo servidor RolePlay)
- **AntiRol** (solo servidor RolePlay)
- **Trolling** (ambos servidores)
- **Ghosting** (comunicación externa)
- **Insultos** (comportamiento tóxico)
- **Spam** (mensajes repetidos)
- **Otro** → Requiere especificación

#### **✏️ Motivo Personalizado**
Si seleccionas **"Otro"**:
- **Campo de texto** adicional aparece
- **Máximo 150 caracteres**
- **Obligatorio especificar** la razón
- **Contador de caracteres** incluido

#### **🚨 Validaciones por Servidor**
- **Servidor Normal**: Freekill y AntiRol NO son sancionables
- **Servidor RolePlay**: Todas las opciones disponibles
- **Sistema inteligente** → Te avisa si seleccionas motivo no válido

### **🖥️ Selección de Servidor**

#### **📻 Opciones Radio**
- **🌐 Normal** → Servidor principal de SCP:SL
- **🎭 RolePlay** → Servidor temático con roles específicos

#### **🎯 Validación Automática**
- **Motivos específicos** solo para ciertos servidores
- **Advertencia** si seleccionas combinación no válida

### **📅 Fecha y Hora del Incidente**

#### **📆 Selector de Fecha**
- **Formato**: DD/MM/AAAA
- **Calendario visual** para selección fácil
- **Campo obligatorio**
- **Ícono de calendario** para claridad

#### **🕐 Selector de Hora**
- **Formato**: HH:MM (24 horas)
- **Selector visual** de tiempo
- **Campo obligatorio**
- **Precisión importante** para investigación

### **📎 Evidencias**

#### **🎥 Requisitos de Pruebas**
- **Obligatorio** incluir al menos una URL
- **Debe contener "http"** para validación
- **Preferiblemente videos** que demuestren el incidente
- **Máximo 150 caracteres** por limitaciones técnicas

#### **📝 Campo de Texto**
- **Área multilínea** para múltiples URLs
- **Placeholder descriptivo** 
- **Contador de caracteres**
- **Validación automática** de formato URL

#### **💡 Tipos de Evidencia Aceptados**
- **Videos** → YouTube, Streamable, Drive, etc.
- **Capturas** → Imgur, Drive, etc.
- **Clips** → Twitch, Medal, etc.
- **Evitar** → URLs temporales o privadas

---

## ⚠️ Advertencias y Validaciones

### **🚨 Advertencia Principal**
> **"Los reportes falsos pueden resultar en sanciones para su cuenta. Asegúrese de tener pruebas suficientes."**

### **🔍 Validaciones Automáticas**
- **Jugador válido** → Debe existir en sistema
- **Motivo apropiado** → Según servidor seleccionado
- **URL válida** → Debe contener protocolo http
- **Fecha coherente** → No futuras ni muy antiguas
- **Campos obligatorios** → Todos completos

### **❌ Mensajes de Error Comunes**
- *"Debes seleccionar un jugador!"*
- *"Los motivos seleccionados no son sancionables en el servidor normal!"*
- *"Debe proporcionar una URL válida como prueba!"*
- *"No puedes reportarte a ti mismo!"*

---

## 🔄 Proceso de Envío

### **📋 Diálogo de Confirmación**
Antes del envío final aparece un diálogo con:
- **Resumen completo** de todos los datos
- **Última oportunidad** para revisar
- **Botones**: "Confirmar" o "Cancelar"

### **✅ Envío Exitoso**
- **Mensaje de confirmación** inmediato
- **Guardado automático** en base de datos
- **Notificación** al equipo de moderación
- **Pantalla de éxito** con resumen

### **❌ Errores Posibles**
- **Límite excedido** → Demasiados reportes activos
- **Datos inválidos** → Campos mal completados
- **Error de sistema** → Problema técnico interno

---

## 📊 Límites y Restricciones

### **🔢 Límite de Reportes Activos**
- **Máximo por usuario** → Configurado por administradores
- **Solo reportes pendientes** cuentan para el límite
- **Reportes resueltos** no afectan el contador
- **Reset automático** cuando se procesan

### **⏳ Tiempo de Procesamiento**
- **Orden de llegada** → Primero en llegar, primero en procesarse
- **Revisión manual** → Staff revisa cada caso individualmente
- **Tiempo variable** → Según complejidad del caso

### **📈 Estados de Reporte**
- **⏳ Pendiente** → En cola de revisión
- **✅ Aceptado** → Se tomó acción contra el jugador
- **❌ Rechazado** → No se encontraron infracciones
- **🔍 En revisión** → Staff investigando activamente

---

## 💡 Consejos para Reportes Efectivos

### **🎯 Mejores Prácticas**
- **Sé específico** → Describe exactamente qué pasó
- **Incluye contexto** → Situación previa al incidente
- **Tiempo exacto** → Facilita encontrar logs del servidor
- **Múltiples ángulos** → Si tienes varios videos, mejor

### **📹 Evidencias de Calidad**
- **Video claro** → Resolución mínima 720p
- **Audio incluido** → Para casos de insultos/spam
- **Duración adecuada** → Antes, durante y después del incidente
- **Sin edición** → Material original sin cortes

### **🚫 Qué Evitar**
- **Reportes venganza** → Por haber perdido una partida
- **Evidencias falsas** → Editadas o fuera de contexto
- **Reportes masivos** → Del mismo jugador repetidamente
- **URLs privadas** → Que requieran permisos especiales

---

## 🔗 Seguimiento de Reportes

### **📊 Consultar Estado**
- **Página de infracciones** → Pestaña "Reportes"
- **Lista completa** → Todos tus reportes enviados
- **Estado actual** → Pendiente, Aceptado, Rechazado
- **Fechas** → Cuándo enviaste y cuándo se resolvió

### **📞 Contacto para Dudas**
- **[Discord](https://discord.neoncommunity.eu/)** → Canal de soporte o tickets
- **No spam** → Un mensaje es suficiente
- **Paciencia** → El proceso toma tiempo

---

## 🔗 Enlaces Relacionados

- **[[Ver Mis Sanciones]]** - Consultar el estado de tus reportes
- **[[Gestión de Perfil]]** - Ver tu historial de reportes enviados
- **[[Panel de Moderación]]** - Para staff: gestionar reportes
- **[[Gestión de Reportes]]** - Herramientas administrativas
- **[[Navegación Básica]]** - Moverse por el panel
- **[[Problemas Comunes]]** - Soluciones frecuentes

---

<div align="center">

**🚩 Juntos Mantenemos la Comunidad Segura**

¿Problemas enviando reportes? Contacta en [Discord](https://discord.neoncommunity.eu/) o consulta **[[FAQ]]**

</div>