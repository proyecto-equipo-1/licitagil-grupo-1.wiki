# 🧪 Pruebas Automatizadas - LicitAgil

## 🛠️ Herramienta de Testing

### **Cypress** - End-to-End Testing
- **Framework**: Cypress 13.17.0
- **Tipo**: End-to-End (E2E) Testing
- **Lenguaje**: TypeScript
- **Justificación**: Seleccionado para testing de aplicaciones web React según requerimientos de Entrega 1

---

## 📊 Tipos de Pruebas Implementadas

| Tipo | Archivo | Estado | Descripción |
|------|---------|--------|-------------|
| **E2E CRUD Completo** | [`flujo-crud-completo.cy.ts`](https://github.com/proyecto-equipo-1/licitagil-grupo-1/blob/develop/web/cypress/e2e/flujo-crud-completo.cy.ts) | ✅ | Test principal del flujo completo |
| **E2E Básico** | [`flujo-basico.cy.ts`](https://github.com/proyecto-equipo-1/licitagil-grupo-1/blob/develop/web/cypress/e2e/flujo-basico.cy.ts) | ✅ | Test básico de navegación |

---

## 🎬 Pruebas Implementadas

### 1. **Flujo CRUD Completo** 
**Archivo**: [`web/cypress/e2e/flujo-crud-completo.cy.ts`](https://github.com/proyecto-equipo-1/licitagil-grupo-1/blob/develop/web/cypress/e2e/flujo-crud-completo.cy.ts)

**Pasos del test**:
1. **CREAR**: Nueva licitación con PDF
2. **BUSCAR**: Búsqueda por título
3. **VER DETALLE**: Visualización completa
4. **EDITAR**: Modificación de datos
5. **VERIFICAR**: Persistencia de cambios
6. **ELIMINAR**: Eliminación con confirmación
7. **CONFIRMAR**: Verificación final

### 2. **Flujo Básico**
**Archivo**: [`web/cypress/e2e/flujo-basico.cy.ts`](https://github.com/proyecto-equipo-1/licitagil-grupo-1/blob/develop/web/cypress/e2e/flujo-basico.cy.ts)

**Funcionalidades**: Navegación básica y creación simple

---

## 📸 Evidencias de Pruebas

### **Video Completo**:
- 🎬 [`flujo-crud-completo.cy.ts.mp4`](https://github.com/proyecto-equipo-1/licitagil-grupo-1/blob/develop/docs/Video%20Test/flujo-crud-completo.cy.ts.mp4) - Grabación completa del test

### **Screenshots por Paso**:
📁 **Directorio**: [`docs/Screenshots test/`](https://github.com/proyecto-equipo-1/licitagil-grupo-1/tree/develop/docs/Screenshots%20test)

| Paso | Screenshot | Descripción |
|------|------------|-------------|
| CREAR | [`01-inicio-crear-licitacion.png`](https://github.com/proyecto-equipo-1/licitagil-grupo-1/blob/develop/docs/Screenshots%20test/01-inicio-crear-licitacion.png) | Estado inicial |
| | [`02-formulario-creacion-vacio.png`](https://github.com/proyecto-equipo-1/licitagil-grupo-1/blob/develop/docs/Screenshots%20test/02-formulario-creacion-vacio.png) | Formulario vacío |
| | [`03-formulario-completado.png`](https://github.com/proyecto-equipo-1/licitagil-grupo-1/blob/develop/docs/Screenshots%20test/03-formulario-completado.png) | Formulario lleno |
| | [`04-formulario-con-pdf-listo.png`](https://github.com/proyecto-equipo-1/licitagil-grupo-1/blob/develop/docs/Screenshots%20test/04-formulario-con-pdf-listo.png) | Con PDF adjunto |
| | [`05-licitacion-creada-exitosamente.png`](https://github.com/proyecto-equipo-1/licitagil-grupo-1/blob/develop/docs/Screenshots%20test/05-licitacion-creada-exitosamente.png) | Creación exitosa |
| BUSCAR | [`06-listado-inicial.png`](https://github.com/proyecto-equipo-1/licitagil-grupo-1/blob/develop/docs/Screenshots%20test/06-listado-inicial.png) | Listado inicial |
| | [`07-escribiendo-busqueda.png`](https://github.com/proyecto-equipo-1/licitagil-grupo-1/blob/develop/docs/Screenshots%20test/07-escribiendo-busqueda.png) | Campo de búsqueda |
| | [`08-resultados-busqueda.png`](https://github.com/proyecto-equipo-1/licitagil-grupo-1/blob/develop/docs/Screenshots%20test/08-resultados-busqueda.png) | Resultados filtrados |
| DETALLE | [`09-detalle-licitacion-completo.png`](https://github.com/proyecto-equipo-1/licitagil-grupo-1/blob/develop/docs/Screenshots%20test/09-detalle-licitacion-completo.png) | Vista de detalle |
| | [`10-detalle-verificado.png`](https://github.com/proyecto-equipo-1/licitagil-grupo-1/blob/develop/docs/Screenshots%20test/10-detalle-verificado.png) | Información completa |
| EDITAR | [`11-formulario-edicion-prepoblado.png`](https://github.com/proyecto-equipo-1/licitagil-grupo-1/blob/develop/docs/Screenshots%20test/11-formulario-edicion-prepoblado.png) | Formulario pre-llenado |
| | [`12-formulario-modificado.png`](https://github.com/proyecto-equipo-1/licitagil-grupo-1/blob/develop/docs/Screenshots%20test/12-formulario-modificado.png) | Con modificaciones |
| | [`13-licitacion-editada-exitosamente.png`](https://github.com/proyecto-equipo-1/licitagil-grupo-1/blob/develop/docs/Screenshots%20test/13-licitacion-editada-exitosamente.png) | Edición exitosa |
| VERIFICAR | [`14-verificacion-cambios-guardados.png`](https://github.com/proyecto-equipo-1/licitagil-grupo-1/blob/develop/docs/Screenshots%20test/14-verificacion-cambios-guardados.png) | Persistencia verificada |
| ELIMINAR | [`15-antes-de-eliminar.png`](https://github.com/proyecto-equipo-1/licitagil-grupo-1/blob/develop/docs/Screenshots%20test/15-antes-de-eliminar.png) | Antes de eliminar |
| | [`16-boton-eliminar-no-encontrado.png`](https://github.com/proyecto-equipo-1/licitagil-grupo-1/blob/develop/docs/Screenshots%20test/16-boton-eliminar-no-encontrado.png) | Proceso eliminación |
| | [`17-listado-para-verificar-eliminacion.png`](https://github.com/proyecto-equipo-1/licitagil-grupo-1/blob/develop/docs/Screenshots%20test/17-listado-para-verificar-eliminacion.png) | Verificación final |

### **Documentación Visual**:
- 📄 **[Evidencias Visuales](https://github.com/proyecto-equipo-1/licitagil-grupo-1/blob/develop/docs/evidencias-visuales.md)** - Guía completa de evidencias
- 📄 **[Flujo Testing Visual](https://github.com/proyecto-equipo-1/licitagil-grupo-1/blob/develop/docs/flujo-testing-visual.md)** - Resumen visual paso a paso

---

## 🔧 Configuración de Pruebas

### **Archivos de Configuración**:
- **[Cypress Config](https://github.com/proyecto-equipo-1/licitagil-grupo-1/blob/develop/web/cypress.config.ts)**: Configuración principal
- **[Commands](https://github.com/proyecto-equipo-1/licitagil-grupo-1/blob/develop/web/cypress/support/commands.ts)**: Comandos personalizados
- **[E2E Support](https://github.com/proyecto-equipo-1/licitagil-grupo-1/blob/develop/web/cypress/support/e2e.ts)**: Configuración global
- **[Test Data](https://github.com/proyecto-equipo-1/licitagil-grupo-1/tree/develop/web/cypress/fixtures)**: Datos de prueba

### **Ejecución**:
```bash
# Modo interactivo
cd web && npm run cypress:open

# Modo headless  
cd web && npm run cypress:run

# Test específico
cd web && npx cypress run --spec "cypress/e2e/flujo-crud-completo.cy.ts"
```

### **Prerrequisitos**:
- Backend: `http://localhost:3000`
- Frontend: `http://localhost:5173`
- PostgreSQL con datos de prueba

## 📊 Resultados

### **Últimos Resultados**:
```
✅ Tests: 7
✅ Passing: 7  
❌ Failing: 0
⏱️ Duration: ~1 minute
📊 Success Rate: 100%
```

### **Cobertura CRUD**:
- ✅ **CREATE**: Formulario + PDF + Validaciones
- ✅ **READ**: Listado + Búsqueda + Detalle + PDF
- ✅ **UPDATE**: Edición + Persistencia
- ✅ **DELETE**: Eliminación + Confirmación

---

*Para más detalles técnicos consultar: [`testing-strategy.md`](https://github.com/proyecto-equipo-1/licitagil-grupo-1/blob/develop/docs/testing-strategy.md)*