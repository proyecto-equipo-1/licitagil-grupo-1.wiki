# 🛡️ Supuestos y Dependencias - LicitAgil

## 📋 Resumen

Este documento describe las **condiciones asumidas durante el desarrollo** y los **factores externos** que influyen en el proyecto LicitAgil, según los requerimientos de la Entrega 1.

---

## 🎯 Supuestos del Desarrollo

### **Supuestos de Funcionalidad**
- **Sin autenticación**: Sistema de acceso público sin login
- **Un usuario**: No hay concurrencia ni múltiples sesiones
- **CRUD básico**: Operaciones simples sin workflow complejo
- **Solo PDFs**: Gestión únicamente de archivos PDF (máx. 10MB)
- **Estados simples**: Tres estados de licitación son suficientes

### **Supuestos Técnicos**
- **Navegadores modernos**: Chrome, Firefox, Safari, Edge actualizados
- **Entorno local**: Desarrollo en máquinas locales con Docker
- **Red confiable**: Conexión estable sin restricciones de firewall
- **Datos no sensibles**: Sin información confidencial o crítica

---

## 🔗 Dependencias Externas

### **Infraestructura Requerida**
- **Node.js**: 20.0.0 o superior
- **Docker**: 24.0.0 o superior para PostgreSQL
- **npm**: 10.0.0 o superior para gestión de paquetes
- **Git**: Para control de versiones

### **Servicios y Herramientas**
- **PostgreSQL**: Base de datos en contenedor Docker
- **GitHub**: Repositorio y colaboración
- **JIRA**: Gestión de proyecto
- **Cypress**: Framework de testing E2E

### **Dependencias de Librerías**
- **Frontend**: React 18.3.1, TypeScript, Vite
- **Backend**: Express 4.19.2, Prisma 5.18.0, Multer
- **Testing**: Cypress 13.13.2

---

## ⚠️ Limitaciones Conocidas

### **Limitaciones Funcionales**
- Sin persistencia de filtros entre sesiones
- Visor PDF dependiente del navegador
- Sin notificaciones en tiempo real
- Búsqueda solo por título

### **Limitaciones Técnicas**
- Sin escalabilidad para múltiples usuarios
- Sin sistema de backup automatizado
- Storage local (no cloud)
- Sin logs de auditoría

---

## 🔄 Factores Externos

### **Académicos**
- **Fecha fija**: Entrega según calendario académico
- **Equipo de 3 personas**: Disponibilidad y coordinación
- **Presentación**: Máximo 25 minutos de demo
- **Evaluación grupal**: Nota única para todo el equipo

### **Tecnológicos**
- **Entorno de evaluación**: Debe soportar Docker y Node.js
- **Compatibilidad**: Funcionalidad depende del navegador del evaluador
- **Red institucional**: Acceso a puertos 3000, 5173, 5432

---

## 📋 Plan de Contingencia

### **Mitigaciones**
- **Video de demo**: Backup en caso de fallas técnicas
- **Documentación completa**: README y Wiki detallados
- **Tests automatizados**: Validación previa con Cypress
- **Setup alternativo**: Instalación nativa si Docker falla

### **Verificaciones Pre-Demo**
- ✅ Entorno limpio funcionando
- ✅ Tests pasando al 100%
- ✅ Acceso a repositorio y JIRA
- ✅ Datos de prueba preparados