# 📚 Glosario

Definiciones de términos técnicos, jerga de la comunidad y conceptos importantes utilizados en el panel de NeonCommunity y el ecosistema de SCP: Secret Laboratory.

---

## 🔤 Navegación Alfabética

**[A](#a)** | **[B](#b)** | **[C](#c)** | **[D](#d)** | **[E](#e)** | **[F](#f)** | **[G](#g)** | **[H](#h)** | **[I](#i)** | **[J](#j)** | **[K](#k)** | **[L](#l)** | **[M](#m)** | **[N](#n)** | **[O](#o)** | **[P](#p)** | **[Q](#q)** | **[R](#r)** | **[S](#s)** | **[T](#t)** | **[U](#u)** | **[V](#v)** | **[W](#w)** | **[X](#x)** | **[Y](#y)** | **[Z](#z)**

---

## 🎯 Términos Más Buscados

### **🔥 Top 10 Términos Esenciales**

1. **[[Ban](#ban)]** → Sanción que impide acceso al servidor
2. **[[SCP:SL](#scpsl)]** → SCP: Secret Laboratory (el juego)
3. **[[Remote Admin](#remote-admin)]** → Panel administrativo nativo del juego
4. **[[OAuth](#oauth)]** → Sistema de autenticación con Discord/Steam
5. **[[Staff](#staff)]** → Equipo de moderación y administración
6. **[[SlRole](#slrole)]** → Rol específico en el servidor de SCP:SL
7. **[[Warn](#warn)]** → Advertencia por comportamiento inadecuado
8. **[[Mute](#mute)]** → Restricción de comunicación
9. **[[Freekill](#freekill)]** → Matar sin razón válida en el juego
10. **[[DoNotTrack](#donottrack)]** → Configuración de privacidad del usuario

---

## A

### **Admin / Administrador**
**Tipo:** Rol de Staff  
**Definición:** Usuario con permisos elevados para gestionar el panel, usuarios y configuraciones del sistema. Jerarquía superior a moderadores.  
**Ejemplo:** Los admins pueden crear roles, gestionar configuraciones y supervisar staff.  
**Ver también:** [[Staff](#staff)], [[Moderador](#moderador)]

### **API Key**
**Tipo:** Seguridad  
**Definición:** Clave de autenticación única utilizada por el cliente Unity para comunicarse con el panel web.  
**Ejemplo:** El servidor SCP:SL usa una API key para reportar estadísticas al panel.  
**Ver también:** [[Cliente Unity](#cliente-unity)], [[Bearer Token](#bearer-token)]

### **Antirrol / AntiRol**
**Tipo:** Infracción  
**Definición:** Comportamiento que va contra el roleplay esperado en el servidor, rompiendo la inmersión del juego.  
**Ejemplo:** Un D-Class comportándose como staff de la Fundación sería antirrol.  
**Ver también:** [[Roleplay](#roleplay)], [[Warn](#warn)]

### **Avatar**
**Tipo:** Interfaz  
**Definición:** Imagen de perfil del usuario, sincronizada automáticamente desde Discord.  
**Ejemplo:** Tu avatar aparece junto a tu nombre en las listas del panel.  
**Ver también:** [[Discord](#discord)], [[Sincronización](#sincronización)]

---

## B

### **Ban**
**Tipo:** Sanción  
**Definición:** Sanción que impide completamente el acceso del usuario al servidor durante un período determinado o permanentemente.  
**Tipos:** Temporal, permanente, escalado según reincidencia  
**Ejemplo:** Un ban de 1 día por teamkill impide jugar durante 24 horas.  
**Ver también:** [[Sanción](#sanción)], [[Escalada](#escalada)], [[BanManager](#banmanager)]

### **BanManager**
**Tipo:** Sistema  
**Definición:** Componente del código que gestiona automáticamente las sanciones de ban, incluyendo duración, escalada y notificaciones.  
**Funciones:** Calcular duración, aplicar escalada, notificar por Discord  
**Ver también:** [[Escalada](#escalada)], [[Singleton](#singleton)]

### **Bearer Token**
**Tipo:** Seguridad  
**Definición:** Token de autenticación JWT utilizado para verificar la identidad en las comunicaciones API.  
**Uso:** Incluido en headers HTTP para autorizar requests  
**Ver también:** [[JWT](#jwt)], [[API Key](#api-key)]

### **Beta Tester**
**Tipo:** Comunidad  
**Definición:** Usuario que prueba versiones preliminares del panel para detectar bugs y proporcionar feedback.  
**Beneficios:** Acceso anticipado a funcionalidades, reconocimiento en changelog  
**Ver también:** [[Bug](#bug)], [[Feedback](#feedback)]

### **Blazor**
**Tipo:** Tecnología  
**Definición:** Framework de Microsoft para crear aplicaciones web usando C# en lugar de JavaScript.  
**Variante:** Blazor Server utilizado en el panel de NeonCommunity  
**Ver también:** [[MudBlazor](#mudblazor)], [[Framework](#framework)]

### **Bug**
**Tipo:** Técnico  
**Definición:** Error o comportamiento inesperado en el software que debe ser corregido.  
**Clasificación:** Crítico, alto, medio, bajo según impacto  
**Ejemplo:** Un bug crítico sería la imposibilidad de aplicar bans.  
**Ver también:** [[GitHub](#github)], [[Hotfix](#hotfix)]

---

## C

### **Cache**
**Tipo:** Técnico  
**Definición:** Almacenamiento temporal de datos para mejorar rendimiento y reducir consultas repetitivas.  
**Problema común:** Cache corrupto puede causar datos desactualizados  
**Solución:** Limpiar cache del navegador con Ctrl+F5  
**Ver también:** [[Performance](#performance)], [[Cookies](#cookies)]

### **Changelog**
**Tipo:** Documentación  
**Definición:** Registro cronológico de todos los cambios, mejoras y correcciones realizadas en el panel.  
**Contenido:** Nuevas funcionalidades, bugs resueltos, mejoras técnicas  
**Ver también:** [[Versión](#versión)], [[Release](#release)]

### **Cliente Unity**
**Tipo:** Tecnología  
**Definición:** Plugin desarrollado en .NET 4.8 que conecta el servidor SCP:SL con el panel web.  
**Funciones:** Sincronizar roles, enviar estadísticas, detectar sanciones  
**Ver también:** [[Plugin](#plugin)], [[.NET Framework](#net-framework)]

### **Cookies**
**Tipo:** Técnico  
**Definición:** Pequeños archivos que almacenan información de sesión y preferencias del usuario.  
**Uso:** Mantener login, recordar configuraciones, tema oscuro/claro  
**Ver también:** [[Sesión](#sesión)], [[Cache](#cache)]

---

## D

### **Dashboard**
**Tipo:** Interfaz  
**Definición:** Panel principal que muestra resumen de información importante y acceso rápido a funcionalidades.  
**Contenido:** Estadísticas personales, notificaciones, accesos rápidos  
**Ver también:** [[Interfaz](#interfaz)], [[UX](#ux)]

### **Discord**
**Tipo:** Plataforma  
**Definición:** Aplicación de comunicación donde se encuentra la comunidad oficial de NeonCommunity.  
**Integración:** Login obligatorio, sincronización de roles, bot automatizado  
**Ver también:** [[OAuth](#oauth)], [[Bot](#bot)], [[Sincronización](#sincronización)]

### **DoNotTrack**
**Tipo:** Privacidad  
**Definición:** Configuración que permite al usuario limitar el seguimiento de sus datos y estadísticas.  
**Efecto:** Reduce visibilidad de estadísticas para otros usuarios  
**Ver también:** [[Privacidad](#privacidad)], [[Configuración](#configuración)]

---

## E

### **Entity Framework**
**Tipo:** Tecnología  
**Definición:** ORM (Object-Relational Mapping) que facilita el trabajo con bases de datos desde aplicaciones .NET.  
**Ventajas:** Code-first, migraciones automáticas, consultas LINQ  
**Ver también:** [[ORM](#orm)], [[Base de Datos](#base-de-datos)]

### **Escalada**
**Tipo:** Sistema  
**Definición:** Incremento automático de la severidad de sanciones basado en el historial de infracciones del usuario.  
**Niveles:** Muy Leve → Leve → Moderada → Grave → Muy Grave  
**Ejemplo:** Primera infracción leve: 8h, segunda: 12h, tercera: 1 día  
**Ver también:** [[Sanción](#sanción)], [[BanManager](#banmanager)]

### **Endpoint**
**Tipo:** API  
**Definición:** URL específica en la API que acepta requests y devuelve datos estructurados.  
**Ejemplo:** `/api/users/{id}/profile` devuelve información del usuario  
**Ver también:** [[API](#api)], [[REST](#rest)]

---

## F

### **FAQ**
**Tipo:** Documentación  
**Definición:** Frequently Asked Questions - Preguntas frecuentes con respuestas rápidas.  
**Propósito:** Resolver dudas comunes sin necesidad de contactar soporte  
**Ver también:** [[Documentación](#documentación)], [[Soporte](#soporte)]

### **Framework**
**Tipo:** Tecnología  
**Definición:** Conjunto de herramientas y librerías que facilitan el desarrollo de aplicaciones.  
**Ejemplos:** ASP.NET Core (backend), Blazor (frontend), MudBlazor (UI)  
**Ver también:** [[Blazor](#blazor)], [[ASP.NET](#aspnet)]

### **Freekill**
**Tipo:** Infracción  
**Definición:** Acto de matar a otro jugador sin justificación válida según las reglas del servidor.  
**Contexto:** Infracción común en SCP:SL que resulta in warns o bans  
**Ver también:** [[Infracción](#infracción)], [[Sanción](#sanción)]

---

## G

### **GitHub**
**Tipo:** Plataforma  
**Definición:** Plataforma de desarrollo donde se aloja el código del proyecto y se gestionan issues y releases.  
**Uso:** Reportar bugs, sugerir mejoras, seguir desarrollo  
**Ver también:** [[Issue](#issue)], [[Bug](#bug)]

### **Guild**
**Tipo:** Discord  
**Definición:** Término técnico para referirse a un servidor de Discord.  
**Contexto:** Guild ID se usa para identificar el servidor oficial de NeonCommunity  
**Ver también:** [[Discord](#discord)], [[Bot](#bot)]

---

## H

### **Hotfix**
**Tipo:** Desarrollo  
**Definición:** Corrección rápida y urgente de un bug crítico que se despliega inmediatamente.  
**Características:** No espera al siguiente release, soluciona problemas graves  
**Ver también:** [[Bug](#bug)], [[Release](#release)]

### **HTTP**
**Tipo:** Protocolo  
**Definición:** Protocolo de comunicación usado para transferir datos entre el navegador y el servidor.  
**Códigos comunes:** 200 (OK), 403 (Forbidden), 404 (Not Found), 500 (Error interno)  
**Ver también:** [[API](#api)], [[REST](#rest)]

---

## I

### **Infracción**
**Tipo:** Reglas  
**Definición:** Violación de las reglas establecidas del servidor que puede resultar en sanciones.  
**Tipos:** Freekill, antirrol, toxicidad, teamkill, etc.  
**Ver también:** [[Sanción](#sanción)], [[Warn](#warn)]

### **Interfaz**
**Tipo:** Diseño  
**Definición:** Elementos visuales y de interacción que permiten al usuario navegar y usar el panel.  
**Componentes:** Botones, menús, tablas, formularios, iconos  
**Ver también:** [[UX](#ux)], [[UI](#ui)]

### **Issue**
**Tipo:** GitHub  
**Definición:** Reporte de bug o solicitud de funcionalidad creado en GitHub para seguimiento.  
**Tipos:** Bug report, feature request, documentation  
**Ver también:** [[GitHub](#github)], [[Bug](#bug)]

---

## J

### **JWT**
**Tipo:** Seguridad  
**Definición:** JSON Web Token - Estándar para transmitir información de forma segura entre partes.  
**Uso:** Autenticación de usuarios, validación de sesiones  
**Ver también:** [[Bearer Token](#bearer-token)], [[Autenticación](#autenticación)]

---

## L

### **Log**
**Tipo:** Sistema  
**Definición:** Registro detallado de eventos, acciones y errores que ocurren en el sistema.  
**Tipos:** Logs de auditoría, logs de error, logs de acceso  
**Ver también:** [[Auditoría](#auditoría)], [[Debugging](#debugging)]

---

## M

### **Moderador**
**Tipo:** Rol de Staff  
**Definición:** Usuario con permisos para aplicar sanciones básicas y gestionar reportes.  
**Permisos:** Warns, mutes, kicks, gestión de reportes  
**Jerarquía:** Por debajo de administradores, por encima de usuarios normales  
**Ver también:** [[Staff](#staff)], [[Admin](#admin-administrador)]

### **MudBlazor**
**Tipo:** Tecnología  
**Definización:** Biblioteca de componentes UI para Blazor basada in Material Design.  
**Componentes:** Tablas, botones, formularios, navegación, temas  
**Ver también:** [[Blazor](#blazor)], [[UI](#ui)]

### **Mute**
**Tipo:** Sanción  
**Definición:** Restricción que impide al usuario comunicarse por chat de texto o voz en el servidor.  
**Tipos:** Text mute, voice mute, global mute  
**Ver también:** [[Sanción](#sanción)], [[Chat](#chat)]

---

## N

### **.NET Framework**
**Tipo:** Tecnología  
**Definición:** Plataforma de desarrollo de Microsoft utilizada para crear aplicaciones.  
**Versión:** .NET 4.8 para cliente Unity, .NET 8 para panel web  
**Ver también:** [[Cliente Unity](#cliente-unity)], [[Framework](#framework)]

---

## O

### **OAuth**
**Tipo:** Autenticación  
**Definición:** Protocolo de autorización que permite login seguro usando cuentas de terceros.  
**Servicios:** Discord OAuth2, Steam OpenID  
**Proceso:** Automático y obligatorio al acceder al panel  
**Ver también:** [[Autenticación](#autenticación)], [[Login](#login)]

### **ORM**
**Tipo:** Tecnología  
**Definición:** Object-Relational Mapping - Técnica que permite trabajar con bases de datos usando objetos.  
**Ejemplo:** Entity Framework Core convierte tablas en clases C#  
**Ver también:** [[Entity Framework](#entity-framework)], [[Base de Datos](#base-de-datos)]

---

## P

### **Panel**
**Tipo:** Sistema  
**Definición:** Interfaz web que permite gestionar usuarios, sanciones, reportes y configuraciones.  
**URL:** panel.neoncommunity.eu
**Ver también:** [[Interfaz](#interfaz)], [[Dashboard](#dashboard)]

### **Performance**
**Tipo:** Técnico  
**Definición:** Medida de qué tan rápido y eficientemente funciona el sistema.  
**Métricas:** Tiempo de carga, uso de memoria, consultas por segundo  
**Ver también:** [[Optimización](#optimización)], [[Cache](#cache)]

### **Plugin**
**Tipo:** Extensión  
**Definición:** Complemento que añade funcionalidades específicas a una aplicación base.  
**Ejemplo:** Cliente Unity es un plugin para servidores SCP:SL  
**Ver también:** [[Cliente Unity](#cliente-unity)], [Mod](#mod)]

### **Privacidad**
**Tipo:** Configuración  
**Definición:** Control sobre qué información personal es visible para otros usuarios.  
**Configuración:** DoNotTrack para limitar tracking de estadísticas  
**Ver también:** [[DoNotTrack](#donottrack)], [[Configuración](#configuración)]

---

## R

### **Rate Limiting**
**Tipo:** Seguridad  
**Definición:** Límite en la cantidad de requests que se pueden hacer en un período de tiempo.  
**Propósito:** Prevenir spam y ataques DDoS  
**Ver también:** [[API](#api)], [[Seguridad](#seguridad)]

### **Remote Admin**
**Tipo:** Herramienta  
**Definición:** Panel de administración nativo de SCP:SL que permite gestionar el servidor.  
**Funciones:** Ban, kick, mute usando interfaz oficial del juego  
**Ver también:** [[SCP:SL](#scpsl)], [[Admin](#admin-administrador)]

### **Reporte**
**Tipo:** Sistema  
**Definición:** Mecanismo que permite a los usuarios reportar comportamientos inadecuados de otros jugadores.  
**Límite:** Máximo 5 reportes activos por usuario  
**Ver también:** [[Infracción](#infracción)], [[Moderación](#moderación)]

### **REST**
**Tipo:** API  
**Definición:** Representational State Transfer - Estilo de arquitectura para servicios web.  
**Métodos:** GET (obtener), POST (crear), PUT (actualizar), DELETE (eliminar)  
**Ver también:** [[API](#api)], [[Endpoint](#endpoint)]

### **Responsive**
**Tipo:** Diseño  
**Definición:** Diseño que se adapta automáticamente a diferentes tamaños de pantalla.  
**Dispositivos:** Desktop, tablet, móvil  
**Ver también:** [[Mobile](#mobile)], [[UI](#ui)]

### **Rol / Role**
**Tipo:** Sistema  
**Definición:** Conjunto de permisos y privilegios asignados a un usuario.  
**Ejemplos:** Admin, Moderador, VIP, Usuario normal  
**Ver también:** [[Permisos](#permisos)], [[SlRole](#slrole)]

### **Roleplay**
**Tipo:** Gameplay  
**Definición:** Estilo de juego donde los jugadores interpretan personajes según el lore de SCP.  
**Servidor:** Servidor específico de roleplay con reglas más estrictas  
**Ver también:** [[Antirrol](#antirrol-antirol)], [[SCP:SL](#scpsl)]

---

## S

### **Sanción**
**Tipo:** Moderación  
**Definición:** Medida disciplinaria aplicada a usuarios que violan las reglas.  
**Tipos:** Warn (advertencia), Mute (silencio), Ban (prohibición)  
**Ver también:** [[Escalada](#escalada)], [[Moderación](#moderación)]

### **SCP:SL**
**Tipo:** Juego  
**Definición:** SCP: Secret Laboratory - Juego multijugador basado en la Fundación SCP.  
**Contexto:** El juego principal de la comunidad NeonCommunity  
**Ver también:** [[Servidor](#servidor)], [[Remote Admin](#remote-admin)]

### **Servidor**
**Tipo:** Infraestructura  
**Definición:** Instancia de SCP:SL donde los jugadores se conectan para jugar.  
**Tipos:** Normal, RolePlay  
**Ver también:** [[SCP:SL](#scpsl)], [[Cliente Unity](#cliente-unity)]

### **Sesión**
**Tipo:** Sistema  
**Definición:** Período de tiempo durante el cual un usuario está autenticado en el panel.  
**Duración:** Variable, puede expirar por inactividad  
**Ver también:** [[Login](#login)], [[Cookies](#cookies)]

### **Sincronización**
**Tipo:** Sistema  
**Definición:** Proceso automático de mantener datos consistentes entre diferentes plataformas.  
**Frecuencia:** Discord cada 60 segundos, SCP:SL al conectar/desconectar  
**Ver también:** [[Discord](#discord)], [[Cliente Unity](#cliente-unity)]

### **SlRole**
**Tipo:** Configuración  
**Definición:** Field en la configuración de roles que mapea roles del panel a rangos del servidor SCP:SL.  
**Ejemplo:** Rol "Moderador" con SlRole "admin" se convierte en admin in-game  
**Ver también:** [[Rol](#rol-role)], [[Servidor](#servidor)]

### **Staff**
**Tipo:** Comunidad  
**Definición:** Equipo de moderadores y administradores que gestionan la comunidad.  
**Roles:** Moderador, Moderador Senior, Admin, Admin Senior  
**Ver también:** [[Moderador](#moderador)], [[Admin](#admin-administrador)]

### **Steam**
**Tipo:** Plataforma  
**Definición:** Plataforma de videojuegos where SCP:SL está disponible y de donde se obtiene el Steam ID.  
**Integración:** Login obligatorio via Steam OpenID  
**Ver también:** [[Steam ID](#steam-id)], [[OAuth](#oauth)]

### **Steam ID**
**Tipo:** Identificador  
**Definición:** Identificador único de cada usuario en la plataforma Steam.  
**Uso:** Identificar jugadores en el servidor SCP:SL  
**Ver también:** [[Steam](#steam)], [[Usuario](#usuario)]

---

## T

### **Teamkill**
**Tipo:** Infracción  
**Definición:** Matar a un compañero de equipo, generalmente considerado una infracción.  
**Contexto:** Puede ser accidental o intencional, sujeto a sanciones  
**Ver también:** [[Infracción](#infracción)], [[Freekill](#freekill)]

### **Tema**
**Tipo:** Interfaz  
**Definición:** Esquema de colores y estilos visuales del panel.  
**Tipos:** Oscuro (predeterminado), claro  
**Detección:** Automática según configuración del sistema operativo  
**Ver también:** [[UI](#ui)], [[Configuración](#configuración)]

---

## U

### **UI**
**Tipo:** Diseño  
**Definición:** User Interface - Interfaz de usuario, elementos visuales con los que interactúa el usuario.  
**Componentes:** Botones, menús, tablas, formularios  
**Ver también:** [[UX](#ux)], [[Interfaz](#interfaz)]

### **Unity**
**Tipo:** Tecnología  
**Definición:** Motor de videojuegos utilizado por SCP:SL, compatible con plugins .NET 4.8.  
**Contexto:** El cliente Unity del panel está desarrollado para esta plataforma  
**Ver también:** [[Cliente Unity](#cliente-unity)], [Plugin](#plugin)]

### **Usuario**
**Tipo:** Sistema  
**Definición:** Persona que utiliza el panel, identificada por su Steam ID y Discord ID.  
**Tipos:** Usuario normal, staff, VIP/donador  
**Ver también:** [[Steam ID](#steam-id)], [[Discord](#discord)]

### **UX**
**Tipo:** Diseño  
**Definición:** User Experience - Experiencia de usuario, cómo se siente al usar el panel.  
**Factores:** Facilidad de uso, intuitividad, velocidad, satisfacción  
**Ver también:** [[UI](#ui)], [[Interfaz](#interfaz)]

---

## V

### **Versión**
**Tipo:** Desarrollo  
**Definición:** Número que identifica una release específica del software.  
**Formato:** Major.Minor.Patch (ej: 2.1.0)  
**Ver también:** [[Release](#release)], [[Changelog](#changelog)]

### **VIP**
**Tipo:** Usuario  
**Definición:** Usuario que ha realizado donaciones y tiene beneficios especiales.  
**Beneficios:** Slot reservado, rol especial, funciones exclusivas  
**Ver también:** [[Donador](#donador)], [[Beneficios](#beneficios)]

---

## W

### **Warn**
**Tipo:** Sanción  
**Definition:** Advertencia aplicada a un usuario por comportamiento inadecuado.  
**Efecto:** Queda en historial, puede acumular para escalada a sanciones mayores  
**Ver también:** [[Sanción](#sanción)], [[Escalada](#escalada)]

### **Webhook**
**Tipo:** Integración  
**Definición:** Mecanismo que permite enviar notificaciones automáticas entre servicios.  
**Uso:** Notificar eventos del panel a Discord automáticamente  
**Ver también:** [[Discord](#discord)], [[Notificación](#notificación)]

---

## 📋 Términos por Categoría

### **🔐 Seguridad y Autenticación**
- [[API Key](#api-key)] - [[Bearer Token](#bearer-token)] - [[JWT](#jwt)] - [[OAuth](#oauth)] - [[Rate Limiting](#rate-limiting)]

### **⚖️ Moderación y Sanciones**
- [[Ban](#ban)] - [[Escalada](#escalada)] - [[Infracción](#infracción)] - [[Mute](#mute)] - [[Sanción](#sanción)] - [[Warn](#warn)]

### **👥 Roles y Usuarios**
- [[Admin](#admin-administrador)] - [[Moderador](#moderador)] - [[Rol](#rol-role)] - [[SlRole](#slrole)] - [[Staff](#staff)] - [[Usuario](#usuario)] - [[VIP](#vip)]

### **🎮 Gaming y SCP:SL**
- [[Antirrol](#antirrol-antirol)] - [[Freekill](#freekill)] - [[Remote Admin](#remote-admin)] - [[Roleplay](#roleplay)] - [[SCP:SL](#scpsl)] - [[Servidor](#servidor)] - [[Teamkill](#teamkill)]

### **💻 Tecnología y Desarrollo**
- [[API](#api)] - [[Blazor](#blazor)] - [[Cliente Unity](#cliente-unity)] - [[Entity Framework](#entity-framework)] - [[Framework](#framework)] - [[GitHub](#github)] - [[MudBlazor](#mudblazor)] - [[.NET Framework](#net-framework)] - [[Plugin](#plugin)] - [[REST](#rest)]

### **🌐 Plataformas e Integración**
- [[Discord](#discord)] - [[GitHub](#github)] - [[Steam](#steam)] - [[Steam ID](#steam-id)] - [[Sincronización](#sincronización)]

### **🎨 Interfaz y Experiencia**
- [[Dashboard](#dashboard)] - [[Interfaz](#interfaz)] - [[Responsive](#responsive)] - [[Tema](#tema)] - [[UI](#ui)] - [[UX](#ux)]

### **📊 Sistema y Administración**
- [[Cache](#cache)] - [[Configuración](#configuración)] - [[Log](#log)] - [[Panel](#panel)] - [[Performance](#performance)] - [[Sesión](#sesión)]

---

## 🔍 ¿No Encuentras un Término?

### **📝 Sugerir Nueva Entrada**
Si hay un término que crees que debería estar en el glosario:

1. **Contacta en Discord** → Canal #sugerencias
2. **Crea issue en GitHub** → Con etiqueta "documentation"
3. **Mensaje directo** → A administradores del panel

### **📚 Recursos Adicionales**
- **[[FAQ]]** → Preguntas frecuentes
- **[[Documentación]]** → Guías completas
- **[[Soporte]]** → Ayuda personalizada

---

<div align="center">

**📚 El Conocimiento es Poder - Domina la Terminología**

¿Hay algún término que no entiendes? Pregunta en [Discord](https://discord.neoncommunity.eu/) o consulta la **[[FAQ]]**

</div>