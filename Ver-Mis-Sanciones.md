# ⚖️ Ver Mis Sanciones

En esta sección puedes consultar todo tu historial de infracciones, desde baneos hasta advertencias y silenciamientos. Mantente informado sobre el estado de tu cuenta y las acciones realizadas por el equipo de moderación.

---

## 🌐 Acceso a Mis Sanciones

### **📍 Formas de Acceder**
- **Desde el menú SCP:SL** → "Infracciones"
- **URL directa**: `https://panel.neoncommunity.eu/scpsl/infractions`
- **Desde tu perfil** → Ver sanciones activas

### **🔐 Requisitos**
- **Estar autenticado** en el panel
- **Haber jugado** al menos una vez en los servidores
- **Tener datos** registrados en el sistema

---

## 🏗️ Estructura de la Página

### **📊 Tarjeta de Usuario**
Información general sobre tu cuenta y actividad:

#### **👤 Datos Principales**
- **Avatar** → Tu imagen de Discord
- **Nombre en el juego** → Tu nickname en SCP:SL
- **ID de Usuario** → Tu identificador único del sistema
- **Tiempo de juego** → Estimación basada en tu actividad

#### **📅 Fechas Importantes**
- **Primera conexión** → Cuándo jugaste por primera vez
- **Última conexión** → Tu sesión más reciente

#### **📈 Resumen de Infracciones**
Tarjetas de resumen con contadores:
- **🔴 Baneos** → Total y activos
- **🟡 Advertencias** → Número total
- **🔵 Silenciamientos** → Total y activos  
- **🟢 Reportes** → Reportes que has enviado

---

## 📑 Sistema de Pestañas

La información se organiza en **4 pestañas principales**:

### **🔨 Pestaña Baneos**

#### **📊 Estado Actual**
Tarjeta informativa que muestra tu estado de baneo en tiempo real:

**🖥️ Servidor Normal:**
- ✅ **No baneado** → Chip verde con check
- ⏱️ **Baneado temporal** → Tiempo restante específico (días, horas, minutos)
- 🚫 **Baneado permanente** → Chip rojo indicando permanencia

**🎭 Servidor RolePlay:**
- Misma lógica que el servidor normal
- Información independiente por servidor
- Estados diferenciados por colores

**📋 Resumen Histórico:**
- **Total de baneos** → Número acumulado
- **Baneos activos** → Si tienes alguno vigente
- **Contadores visuales** → Chips informativos

#### **📋 Historial Completo**
Tabla detallada con todas tus sanciones:

**Columnas de información:**
- **📅 Fecha** → Cuándo se aplicó el baneo
- **🖥️ Servidor** → Normal, RolePlay o Global
- **📝 Razón** → Motivo de la sanción (con tooltip si es largo)
- **⚖️ Severidad** → Muy Leve, Leve, Grave, Muy Grave, Permanente
- **⏱️ Duración** → Tiempo de la sanción o "Permanente"
- **🔄 Estado** → Activo, Cancelado, Expirado

**Características:**
- **Ordenado** por fecha (más reciente primero)
- **Paginación** para muchos registros
- **Responsive** → Se adapta a móvil
- **Tooltips** → Información adicional al hacer hover
- **Colores diferenciados** → Por severidad y estado

### **⚠️ Pestaña Advertencias**

#### **📊 Si no tienes advertencias:**
- **Mensaje positivo** → "Sin advertencias"
- **Icono alegre** → Cara sonriente
- **Motivación** → "¡Continúa cumpliendo las normas!"

#### **📋 Si tienes advertencias:**
Tabla simple con tu historial:
- **📅 Fecha** → Cuándo recibiste la advertencia
- **📝 Razón** → Motivo completo de la advertencia
- **Tooltip** → Razón completa si es muy larga
- **Ordenado** → Por fecha descendente

### **🔇 Pestaña Silenciamientos**

#### **📊 Estado y Contador**
- **Total de silenciamientos** → Histórico completo
- **Silenciamientos activos** → Si tienes alguno vigente
- **Chip informativo** → Resalta los activos

#### **📋 Historial Detallado**
Tabla con información específica:
- **📅 Fecha** → Cuándo se aplicó
- **🎯 Tipo** → Chat Global o Intercomunicador
- **📝 Razón** → Motivo del silenciamiento
- **⏱️ Duración** → Tiempo original del mute
- **🔄 Estado** → Activo con tiempo restante o Expirado

**Características especiales:**
- **Colores por tipo** → Chat Global (rojo), Intercomunicador (amarillo)
- **Tiempo restante** → Para silenciamientos activos
- **Barra de progreso** → Indicador visual de tiempo restante

### **🚩 Pestaña Reportes**

Esta pestaña muestra los **reportes que TÚ has enviado** contra otros jugadores:

#### **📊 Si no has reportado:**
- **Mensaje educativo** → "Sin reportes realizados"
- **Call to action** → "Ver Reglamento"
- **Invitación** → A ayudar manteniendo la comunidad segura

#### **📋 Si tienes reportes:**
**Contadores en la cabecera:**
- **📋 Total** → Número de reportes enviados
- **⏳ Pendientes** → En revisión
- **✅ Aprobados** → Que resultaron en sanción

**Tabla de reportes:**
- **📅 Fecha** → Cuándo enviaste el reporte
- **🖥️ Servidor** → Dónde ocurrió el incidente
- **👤 Usuario Reportado** → ID del jugador reportado
- **📝 Razón** → Motivo del reporte + razón personalizada
- **🔄 Estado** → Pendiente, Aprobado, Rechazado

**Estados visuales:**
- **⏳ Pendiente** → Gris (en revisión)
- **✅ Aprobado** → Verde (se tomó acción)
- **❌ Rechazado** → Rojo (no procedía)

---

## 🎨 Elementos Visuales

### **🎯 Sistema de Colores**
- **🔴 Rojo** → Baneos, errores, rechazados
- **🟡 Amarillo** → Advertencias, pendientes
- **🔵 Azul** → Silenciamientos, información
- **🟢 Verde** → Estados positivos, aprobados
- **⚫ Negro** → Permanente, severo

### **💫 Efectos Interactivos**
- **Hover en tablas** → Resaltado de filas
- **Tooltips informativos** → Información adicional
- **Chips con íconos** → Identificación rápida
- **Animaciones suaves** → Transiciones fluidas

### **📱 Responsividad**
- **Tablas adaptables** → Se desplazan horizontalmente en móvil
- **Tarjetas apilables** → Reorganización en pantallas pequeñas
- **Texto truncado** → Con tooltips para ver completo
- **Paginación centrada** → Navegación fácil

---

## 🔍 Detalles Técnicos

### **⏱️ Cálculo de Tiempo de Juego**
El sistema calcula tu tiempo de juego de dos formas:

1. **Con datos de Playtimes** (preferido):
   - Suma exacta de tiempo registrado
   - Datos precisos de cada sesión

2. **Estimación** (si no hay datos exactos):
   - Basado en primera y última conexión
   - Factor del 8% del tiempo total
   - Estimación más realista

### **🔄 Estados de Sanciones**
- **Activo** → La sanción está vigente
- **Expirado** → Terminó por tiempo
- **Cancelado** → Revocada por staff
- **Permanente** → Sin fecha de expiración

### **📊 Tipos de Servidor**
- **🖥️ Normal** → Servidor principal de SCP:SL
- **🎭 RolePlay** → Servidor temático con roles
- **🌐 Global** → Afecta a todos los servidores

---

## 🚨 Casos Especiales

### **❌ Si nunca has jugado**
- **Página de estado vacío** → Con icono de gaming
- **Mensaje explicativo** → Necesitas jugar primero
- **Botón de acción** → "Ver Servidores Disponibles"
- **Redirección** → A `/scpsl/servers`

### **🎯 Si tienes sanciones activas**
- **Alertas destacadas** → En la parte superior
- **Información específica** → Tiempo restante exacto
- **Contacto** → Información para apelaciones

### **📊 Si no tienes sanciones**
- **Mensajes positivos** → Refuerzo del buen comportamiento
- **Íconos alegres** → Pulgar arriba, caritas sonrientes
- **Motivación** → Para seguir cumpliendo normas

---

## 💡 Consejos de Uso

### **🔍 Navegación Eficiente**
- **Usa las pestañas** → Para ver tipos específicos
- **Revisa estados activos** → En la sección de baneos
- **Consulta fechas** → Para entender el historial
- **Lee las razones** → Para evitar repetir errores

### **📱 En Dispositivos Móviles**
- **Gira la pantalla** → Para ver tablas completas
- **Usa tooltips** → Toca para ver información completa
- **Desplázate** → Las tablas se pueden mover horizontalmente

### **🔔 Apelaciones**
- **Si consideras una sanción injusta** → Contacta en [Discord](https://discord.neoncommunity.eu/)
- **Proporciona evidencia** → Screenshots, logs, testigos
- **Mantén respeto** → En la comunicación con staff
- **Usa el canal apropiado** → `#appeals` o tickets

---

## 🔗 Enlaces Relacionados

- **[[Gestión de Perfil]]** - Ver información completa de tu cuenta  
- **[[Sistema de Reportes]]** - Cómo reportar otros jugadores
- **[[Panel de Moderación]]** - Herramientas para staff
- **[[Primeros Pasos]]** - Configuración inicial del panel
- **[[Navegación Básica]]** - Moverse por el sistema
- **[[Problemas Comunes]]** - Soluciones frecuentes

---

<div align="center">

**⚖️ Juega Limpio, Juega Seguro**

¿Dudas sobre una sanción? Contacta en [Discord](https://discord.neoncommunity.eu/) o consulta **[[FAQ]]**

</div>