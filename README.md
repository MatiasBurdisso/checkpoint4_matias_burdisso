# Checkpoint 4 — Integraciones avanzadas

**Autor:** Matías Burdisso  
**Proyecto:** La Fábrica Coworking  
**Plataforma:** n8n

## Objetivo
Integrar Gmail, HubSpot y Slack mediante OAuth2, conservando la arquitectura multiagente y la memoria de Airtable del módulo anterior.

## Arquitectura corregida

```mermaid
flowchart TD
 A[Gmail Trigger] --> B{Filtro anti auto-reply}
 B -->|Correo automático| X[Fin]
 B -->|Correo permitido| C[AI Agent y parser]
 C --> D{Consulta comercial}
 D -->|Sí| E[Edit Fields4: limpieza]
 E --> F{Validar email}
 F -->|No vacío| G[Search contacts]
 G --> H{Existe contacto}
 H -->|Sí| I[Actualizar contacto existente]
 H -->|No| J[Crear contacto nuevo]
 I --> K[Create a draft]
 J --> K
 K --> L[Slack]
```

- **Anti auto-reply:** seis patrones: `no-reply@`, `out of office`, `auto-reply`, `undeliverable`, `delivery status notification`, `automatic reply`. Se priorizan los campos directos del trigger con respaldo en headers.
- **Limpieza:** Edit Fields4 conserva email, firstname, lastname, company, resumen_consulta y respuesta_sugerida; no incluye los demás campos de entrada.
- **Validación:** el IF Validar email rechaza valores vacíos o compuestos solo por espacios antes del CRM. No constituye una validación integral del formato o identidad del remitente.
- **CRM:** búsqueda previa por email, con ramas diferenciadas para contacto existente y nuevo. Ambas usan la operación nativa Create or Update de HubSpot; están habilitadas.
- **HITL:** Gmail crea un borrador únicamente después de la escritura en CRM. No se envía automáticamente. Slack informa el resultado con texto seleccionado, sin adjuntos.
- **Permisos:** conexiones OAuth2; se limitan los campos mapeados a los necesarios. No se auditó independientemente el alcance exacto de los scopes concedidos.

## Evidencias

### Credenciales OAuth2
![Credenciales](evidencia_credenciales_modulo4.png)

### Prueba 1 — Correo automático
La ejecución se detiene en el IF inicial, sin invocar el agente ni los conectores posteriores.
![Filtro](prueba_1_antireply.png)

### Prueba 2 — Contacto nuevo
La ejecución recorre la rama de creación, luego Gmail Draft y Slack.
![Creación](prueba_2_creacion.png)

### Prueba 3 — Contacto existente
La ejecución recorre la rama de actualización, luego Gmail Draft y Slack.
![Actualización](prueba_3_actualizacion.png)

Las capturas documentan las rutas ejecutadas en n8n. No se incluye una comprobación independiente del número de contactos en HubSpot ni una prueba específica de email vacío.

## Importación
Importar `checkpoint4_matias_burdisso.json` mediante Workflow > Import from File. El JSON es una exportación válida sintácticamente, sin Pin Data y con el workflow inactivo. No se ha certificado su importación en una instancia limpia. En otra instancia será necesario vincular credenciales propias, configurar Gemini y resolver las referencias a los dos subworkflows del módulo anterior y la base de Airtable. No se incluyen tokens OAuth2.
