# 🔐 Autenticación

El Panel de NeonCommunity utiliza un sistema de autenticación OAuth seguro que te permite iniciar sesión usando tus cuentas existentes de Discord y Steam, eliminando la necesidad de crear nuevas credenciales.

---

## 🌟 Métodos de Autenticación

### 🎮 **Discord (Obligatorio)**
- **Proveedor principal** de autenticación
- **Sincronización automática** de roles desde el servidor Discord
- **Avatar y nombre** importados automáticamente
- **Acceso a funciones** según tu rol en Discord

### 🎯 **Steam (Obligatorio)**
- **Vinculación adicional** para estadísticas completas
- **Acceso mejorado** a datos del juego SCP:SL
- **Identificación única** en servidores de juego
- **Estadísticas avanzadas** y logros

---

## 🚀 Iniciar Sesión con Discord

### **Paso 1: Acceso Inicial**

1. Ve a [[panel.neoncommunity.eu](https://panel.neoncommunity.eu/)](https://panel.neoncommunity.eu)
2. Haz clic en el botón **"Iniciar Sesión"**
3. Selecciona **"Continuar con Discord"**

![Botón de Login](https://via.placeholder.com/400x200/7289da/ffffff?text=Iniciar+Sesión+con+Discord)

### **Paso 2: Autorización en Discord**

Se abrirá una ventana de Discord solicitando permisos:

#### ✅ **Permisos Solicitados:**
- **Identificar tu cuenta** - Para crear tu perfil
- **Ver tu email** - Para comunicaciones importantes
- **Ver tus servidores** - Para verificar membresía en NeonCommunity
- **Ver tu avatar** - Para mostrar tu imagen de perfil

#### 🔒 **Permisos NO Solicitados:**
- ❌ Enviar mensajes por ti
- ❌ Acceder a mensajes privados
- ❌ Modificar tu perfil
- ❌ Acceder a otros servidores

### **Paso 3: Confirmación**

1. Haz clic en **"Autorizar"** en Discord
2. Serás redirigido automáticamente al panel
3. Tu perfil se creará automáticamente
4. ¡Ya puedes usar el panel!

---

## 🎯 Vincular Cuenta de Steam

### **¿Por qué vincular Steam?**

- **📊 Estadísticas completas** de SCP: Secret Laboratory
- **🏆 Sistema de logros** y progreso
- **🔍 Identificación única** en servidores
- **📈 Historial de juego** detallado
- **🎮 Integración mejorada** con el cliente Unity

### **Proceso de Vinculación**

#### **Opción 1: Durante el Primer Login**
1. Después de autenticarte con Discord, serás redirigido a Steam

2. Autoriza la aplicación
3. Regresarás al panel con Steam vinculado


### **Información de Steam Requerida**

#### ✅ **Datos Accesibles:**
- **SteamID único** - Para identificación
- **Nombre de usuario** - Para mostrar en perfil
- **Avatar de Steam** - Como imagen alternativa
- **Juegos poseídos** - Solo SCP:SL para verificación
- **Tiempo de juego** - Solo de SCP:SL

#### 🔒 **Datos NO Accesibles:**
- ❌ Lista completa de juegos
- ❌ Inventario de Steam
- ❌ Amigos de Steam
- ❌ Historial de compras
- ❌ Datos de otros juegos

---

## ⚙️ Gestión de Sesiones

### **Múltiples Dispositivos**
- Puedes estar conectado en **varios dispositivos** simultáneamente
- Cada sesión es **independiente** y segura
- **Sincronización** automática entre dispositivos

### **Cerrar Sesión**
#### **Cerrar Sesión Actual:**
1. Haz clic en tu **avatar** (esquina superior derecha)
2. Selecciona **"Cerrar Sesión"**
3. Serás redirigido a la página de login


---

## 🔄 Sincronización Automática

### **Con Discord**
- **Roles**: Se sincronizan cada 5 minutos
- **Avatar**: Se actualiza automáticamente
- **Nombre**: Sincronización en cada login
- **Estado**: Verificación de membresía en servidor

### **Con Steam**
- **Estadísticas**: Actualización cada ronda
- **Tiempo de juego**: Sincronización cada ronda
- **Logros**: Verificación en tiempo real

---

## 🚨 Resolución de Problemas

### ❌ **No puedo iniciar sesión con Discord**

#### **Posibles Causas:**
- No estás en el servidor de Discord de NeonCommunity
- Tu cuenta de Discord está suspendida
- Bloqueador de anuncios interfiere
- Cookies/caché corrupto

#### **Soluciones:**
1. **Únete al servidor Discord** de NeonCommunity
2. **Desactiva bloqueadores** temporalmente
3. **Limpia cookies y caché** del navegador
4. **Prueba en modo incógnito**
5. **Usa otro navegador** para probar

### ❌ **Steam no se vincula correctamente**

#### **Verificaciones:**
- ✅ Tu perfil de Steam debe ser **público**
- ✅ Debes poseer **SCP: Secret Laboratory**
- ✅ Autorización completa en Steam
- ✅ Conexión estable durante el proceso

#### **Pasos para corregir:**
1. Ve a tu **perfil de Steam** → **Editar Perfil**
2. Cambia privacidad a **"Público"**
3. Intenta vincular nuevamente
4. Si persiste, contacta soporte

### ❌ **Los roles no se sincronizan**

#### **Tiempo de espera:**
- La sincronización puede tardar **hasta 5 minutos**
- **Cierra sesión y vuelve a entrar** para forzar actualización
- Si no funciona, espera **15 minutos** más

#### **Verificar en Discord:**
1. Confirma que tienes el **rol correcto** en Discord
2. El rol debe estar **por encima** de otros roles básicos
3. Contacta un **administrador** si no tienes el rol apropiado

### ❌ **Problemas en móvil**

#### **Navegadores recomendados:**
- **Chrome** (Android)
- **Safari** (iOS)
- **Firefox** (ambos)

#### **Configuración:**
- Permite **cookies de terceros** temporalmente
- Acepta **redirecciones** automáticas
- **Actualiza** la aplicación del navegador

---

## 🔒 Seguridad y Privacidad

### **Datos Almacenados**
Solo guardamos la información mínima necesaria:
- **ID único** de Discord/Steam
- **Nombre de usuario** público
- **Avatar** público
- **Roles** asignados
- **Fecha** de último acceso

### **Datos NO Almacenados**
- ❌ Contraseñas (usamos OAuth)
- ❌ Tokens de acceso permanentes
- ❌ Información personal privada
- ❌ Datos de otros servicios
- ❌ Historial de navegación

### **Protección de Cuenta**
- **OAuth seguro** con proveedores oficiales
- **Tokens temporales** con expiración
- **Cifrado** de datos sensibles
- **Logs de auditoría** para administradores
- **Verificación** de integridad constante

---

## ❓ Preguntas Frecuentes

### **¿Puedo usar solo Steam sin [Discord](https://discord.neoncommunity.eu)?**
❌ No. Discord es obligatorio ya que gestiona los roles y permisos del sistema.

### **¿Qué pasa si cambio mi nombre en Discord?**
✅ Se actualiza automáticamente en el siguiente inicio de sesión.

### **¿Puedo desvincular Steam después?**
✅ Sí, desde tu perfil en la sección "Cuentas Vinculadas".

### **¿Los datos son seguros?**
✅ Usamos OAuth estándar de la industria y no almacenamos credenciales.

### **¿Qué pasa si me banean de Discord?**
❌ Perderás acceso al panel hasta que se resuelva la situación en Discord.

### **¿Funciona en todos los navegadores?**
✅ Sí, en navegadores modernos. Recomendamos Chrome, Firefox, Edge o Safari.

---

## 🔗 Enlaces Relacionados

- **[[Primeros Pasos]]** - Configuración inicial completa
- **[[Gestión de Perfil]]** - Personalizar tu cuenta
- **[[Problemas Comunes]]** - Más soluciones
- **[[Navegación Básica]]** - Explorar el panel
- **[[Contacto y Soporte]]** - Ayuda adicional

---

<div align="center">

**🔐 Tu Seguridad es Nuestra Prioridad**

¿Problemas con la autenticación? Contacta en [Discord](https://discord.neoncommunity.eu) o consulta **[[FAQ]]**

</div>