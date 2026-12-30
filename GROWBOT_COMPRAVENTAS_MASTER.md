# BabyLoveGrowth para Compraventas — Documento Maestro de Producto y Construcción

## 0. Propósito de este documento

Este documento define de forma completa el producto que debe construirse: una aplicación SaaS especializada en compraventas de vehículos de ocasión que transforma el stock real de cada concesionario en contenido SEO publicado automáticamente, orientado a conseguir tráfico cualificado y contactos comerciales.

Este documento es la fuente principal de verdad para los modelos de IA, desarrolladores y agentes que participen en el proyecto. Si una decisión futura contradice este documento, debe señalarse antes de implementarse.

---

## 1. Definición exacta del producto

El producto es un sistema SaaS B2B para concesionarios y compraventas de vehículos de ocasión.

El usuario conecta su web e importa su inventario. La aplicación analiza los vehículos disponibles, identifica oportunidades de contenido, genera páginas y artículos optimizados para búsquedas de compradores y los publica en la web del concesionario. Después mide tráfico, posiciones y leads.

### Promesa comercial

> Convierte automáticamente tu stock de vehículos en páginas y contenidos que atraen compradores desde Google.

### Lo que el producto sí hace

- Importa stock real.
- Normaliza los datos de vehículos.
- Detecta errores y campos incompletos.
- Selecciona vehículos y temas prioritarios.
- Genera fichas y contenidos SEO.
- Evita inventar características.
- Publica en WordPress o mediante API.
- Añade enlaces internos y llamadas a la acción.
- Detecta vehículos vendidos o retirados.
- Mide tráfico, posiciones y leads.

### Lo que el producto no hace en el MVP

- No es un CRM completo.
- No gestiona publicidad de pago.
- No crea una red propia de backlinks.
- No publica en todos los portales de vehículos.
- No genera vídeos.
- No intenta sustituir al concesionario.
- No promete posiciones concretas en Google ni menciones garantizadas en ChatGPT.
- No inventa datos mecánicos, equipamiento, historial o disponibilidad.

---

## 2. Usuario objetivo

### Usuario principal

Dueño, gerente o responsable de marketing de un compraventa de vehículos usados.

### Perfil inicial recomendado

- 50 a 500 vehículos de stock.
- Web propia, preferiblemente WordPress.
- Poco tiempo para crear contenido.
- Necesidad de vender vehículos y recibir contactos.
- Interés en SEO local y financiación.
- No necesariamente experto en marketing digital.

### Problemas que resuelve

1. Las fichas de vehículos son pobres o duplicadas.
2. El stock cambia constantemente.
3. La web no posiciona por modelos y ubicaciones.
4. El concesionario no publica contenido regularmente.
5. Los vehículos vendidos permanecen indexados.
6. No se sabe qué vehículos tienen mayor potencial comercial.
7. El tráfico no está conectado con WhatsApp, financiación o reservas.

---

## 3. Flujo completo del sistema

```text
Registro del concesionario
        ↓
Configuración comercial y conexión de la web
        ↓
Importación del stock
        ↓
Normalización y validación de datos
        ↓
Puntuación de oportunidad de cada vehículo
        ↓
Plan de contenidos
        ↓
Generación de borradores mediante IA
        ↓
Validación factual y editorial
        ↓
Aprobación o publicación automática
        ↓
Publicación en la web
        ↓
Enlaces internos y llamadas a la acción
        ↓
Medición de tráfico, posiciones y leads
        ↓
Actualización cuando cambia el stock
```

El sistema debe funcionar con automatizaciones, pero siempre debe dejar visible qué ha hecho, con qué datos y por qué.

---

## 4. Alcance del MVP

La primera versión comercial debe incluir únicamente:

1. Autenticación y organizaciones.
2. Alta de concesionario.
3. Conexión con WordPress mediante REST API.
4. Importación de stock mediante CSV.
5. Normalización de vehículos.
6. Panel de inventario.
7. Generación de fichas SEO.
8. Generación de artículos y páginas de categoría.
9. Revisión automática de datos.
10. Publicación manual o automática.
11. Enlazado interno.
12. CTA a WhatsApp, contacto y financiación.
13. Detección de vehículos vendidos o desaparecidos del feed.
14. Google Search Console y Google Analytics 4.
15. Panel básico de resultados.
16. Suscripciones y límites por plan.

El MVP no debe incorporar funcionalidades periféricas hasta que este flujo sea estable.

---

## 5. Funcionalidades detalladas

## 5.1 Registro y onboarding

El onboarding debe pedir:

- Nombre comercial.
- Razón social opcional.
- URL de la web.
- Provincia, ciudad y zonas de entrega.
- Teléfono.
- WhatsApp.
- Email comercial.
- Horario.
- Marcas prioritarias.
- Servicios: financiación, garantía, entrega, tasación, taller.
- Tono de comunicación.
- URL de privacidad y condiciones.
- Método de importación del stock.

Al finalizar, el sistema debe mostrar una lista de comprobación:

- Web conectada.
- Stock importado.
- Datos comerciales completos.
- Primer vehículo validado.
- Primera pieza de contenido lista.
- Medición conectada.

---

## 5.2 Importación de inventario

### MVP

Admitir CSV con mapeo de columnas configurable.

### Campos mínimos

```text
external_id
brand
model
version
year
mileage
fuel
transmission
body_type
price_cash
price_financed
monthly_payment
location
photos
features
description
status
url
```

### Reglas

- `external_id` identifica de forma estable el vehículo.
- El sistema nunca debe duplicar un vehículo por una nueva importación.
- Las fotos deben guardarse con URL y orden.
- Los campos desconocidos se conservan en `raw_data`.
- Los datos originales se guardan para auditoría.
- Cada importación debe generar un registro de ejecución.
- Los errores deben ser visibles y descargables.

### Estados

```text
active
reserved
sold
hidden
archived
invalid
```

### Sincronización

Cada nueva importación debe:

1. Crear vehículos nuevos.
2. Actualizar vehículos existentes.
3. Detectar vehículos que han desaparecido.
4. Marcar los desaparecidos como `hidden_pending_review`.
5. No eliminar datos históricos.
6. Proponer despublicación, redirección o sustitución.

---

## 5.3 Normalización

La aplicación debe convertir variantes en datos consistentes:

- `VW`, `Volkswagen` → `Volkswagen`.
- `Auto`, `Automático`, `AT` → `Automático`.
- `Gas-oil`, `Diésel`, `Diesel` → `Diésel`.
- Kilometraje con puntos, comas o texto → número entero.
- Precios con símbolos → número decimal.
- Provincias y ciudades → catálogo normalizado.

La normalización nunca puede cambiar silenciosamente un dato crítico. Cada cambio debe tener origen, valor anterior y valor nuevo.

---

## 5.4 Puntuación de oportunidad

Cada vehículo recibe una puntuación de 0 a 100.

### Fórmula inicial

```text
opportunity_score =
  demand_score * 0.30
+ stock_age_score * 0.20
+ price_competitiveness_score * 0.20
+ margin_score * 0.15
+ content_quality_gap_score * 0.15
```

Si algún factor no está disponible, se recalcula con los factores existentes y se muestra la explicación.

### Interpretación

- 80–100: prioridad alta.
- 60–79: prioridad media.
- 0–59: prioridad baja.

### Explicación obligatoria

Cada puntuación debe mostrar frases comprensibles, por ejemplo:

> Prioridad alta porque lleva 74 días en stock, tiene una ficha incompleta, el precio está por debajo de vehículos similares y existe demanda local para este modelo.

En la primera versión, la demanda y la competitividad pueden ser reglas configurables. No se necesita un modelo predictivo complejo.

---

## 5.5 Tipos de contenido

### A. Ficha de vehículo

Debe contener:

- Título SEO.
- URL amigable.
- Meta descripción.
- Descripción comercial.
- Resumen de características.
- Equipamiento confirmado.
- Precio.
- Financiación si existe.
- Garantía si existe.
- Ubicación.
- CTA a WhatsApp.
- CTA de financiación.
- CTA de reserva.
- FAQ generada solo con datos disponibles.
- Schema.org `Vehicle` y `Offer`, cuando sea aplicable.

### B. Página de modelo

Ejemplos:

- Toyota Corolla de segunda mano.
- BMW X1 usado.
- Volkswagen Golf de ocasión.

Debe listar solamente vehículos activos y enlazar a sus fichas.

### C. Página de categoría

Ejemplos:

- SUV de ocasión.
- Coches automáticos usados.
- Coches híbridos de segunda mano.
- Coches familiares.

### D. Página local

Ejemplos:

- Coches de ocasión en Las Palmas.
- Vehículos usados en Gran Canaria.
- Compraventa de coches en Arucas.

No se deben crear páginas locales sin contenido real, vehículos disponibles o servicio efectivo en esa zona.

### E. Guía de compra

Ejemplos:

- Qué revisar al comprar un coche usado.
- Cómo funciona la financiación de un vehículo.
- Qué garantía tiene un coche de ocasión.
- Qué diferencia hay entre comprar al contado y financiar.

### F. Comparativa

Solo debe generarse cuando se disponga de información fiable y no se deben inventar datos técnicos.

---

## 5.6 Reglas de generación de IA

La IA debe seguir estas reglas en todo momento:

1. Usar primero los datos estructurados del concesionario.
2. No inventar equipamiento.
3. No afirmar que un vehículo está disponible si no figura como activo.
4. No afirmar que un vehículo no ha sufrido accidentes si no existe confirmación.
5. No prometer aprobación financiera.
6. No inventar cuotas, TIN, TAE, garantía o plazos.
7. Separar hechos confirmados de lenguaje comercial.
8. Escribir en español de España salvo configuración diferente.
9. Evitar textos repetitivos entre vehículos.
10. No copiar a competidores.
11. No usar superlativos no demostrables.
12. Mantener un tono claro, profesional y orientado a comprador.
13. Señalar campos faltantes antes de publicar.
14. No publicar automáticamente contenido con errores críticos.

### Estados de contenido

```text
generated
fact_checked
needs_review
approved
published
unpublished
rejected
```

### Validación automática

Antes de publicar, comprobar:

- El vehículo existe.
- Está activo.
- El precio coincide con la base de datos.
- La marca y el modelo coinciden.
- No se menciona equipamiento ausente.
- No se menciona una ubicación incorrecta.
- No hay placeholders.
- No hay enlaces rotos.
- Tiene título y meta descripción.
- Tiene una llamada a la acción.

---

## 5.7 Publicación

### WordPress

Usar WordPress REST API con autenticación segura mediante Application Passwords o OAuth cuando esté disponible.

Debe poderse elegir:

- Publicar como borrador.
- Publicar automáticamente.
- Programar.
- Actualizar si cambia el vehículo.
- Despublicar si se vende.

### Reglas de actualización

- Cambio de precio: actualizar ficha y registrar historial.
- Cambio de fotos: actualizar galería.
- Cambio de estado a vendido: retirar CTA de compra.
- Vehículo desaparecido: pedir confirmación antes de borrar.
- Vehículo reservado: mostrar estado configurable.

Nunca se debe borrar permanentemente una URL sin registrar la acción.

---

## 5.8 Enlazado interno

El sistema debe crear enlaces entre:

- Artículos y fichas.
- Fichas y páginas de modelo.
- Fichas y categorías.
- Contenido local y stock disponible.
- Contenido de financiación y CTA financiero.

Cada pieza debe tener entre 3 y 8 enlaces internos cuando existan destinos relevantes.

No se deben crear enlaces solo para alcanzar una cantidad. La relevancia es obligatoria.

---

## 5.9 Leads

El MVP debe registrar:

- Nombre.
- Teléfono.
- Email.
- Vehículo de interés.
- Tipo de solicitud.
- Mensaje.
- Fuente.
- URL de origen.
- Fecha.
- Consentimiento correspondiente.

Tipos de solicitud:

```text
information
whatsapp
financing
reservation
valuation
call_request
```

El lead debe poder enviarse a:

- Email.
- Webhook.
- FINEXT, cuando se solicite financiación.
- CRM futuro.

---

## 5.10 Medición

### Google Search Console

Registrar:

- Impresiones.
- Clics.
- CTR.
- Posición media.
- Consultas.
- Página.

### Google Analytics 4

Registrar eventos:

```text
vehicle_view
whatsapp_click
financing_click
reservation_start
lead_submitted
phone_click
```

### Panel inicial

- Sesiones orgánicas.
- Leads orgánicos.
- Clics en WhatsApp.
- Vehículos con más visitas.
- Páginas publicadas.
- Consultas emergentes.
- Posición media.
- Vehículos vendidos después de recibir tráfico.

---

## 6. Arquitectura técnica

### Frontend

- Next.js.
- React.
- TypeScript.
- Tailwind CSS.
- React Query o equivalente.
- Formularios validados.
- Diseño responsive.

### Backend

- Node.js.
- NestJS o Fastify.
- PostgreSQL.
- Prisma o Drizzle.
- Redis.
- BullMQ para trabajos asíncronos.
- S3 compatible para archivos.

### Servicios internos

```text
web-app
api
worker-import
worker-content
worker-publish
worker-analytics
ai-gateway
billing-service
notification-service
```

### AI Gateway

Ningún módulo debe llamar directamente a un proveedor de modelos. Todas las llamadas pasan por `ai-gateway`.

Debe gestionar:

- Selección de modelo.
- Coste por operación.
- Límites.
- Reintentos.
- Tiempo de espera.
- Registro de prompts y respuestas.
- Versionado de prompts.
- Datos enviados al proveedor.
- Evaluación de calidad.

### Cola de trabajos

Trabajos recomendados:

```text
import_inventory
normalize_inventory
score_vehicle
generate_vehicle_page
generate_article
validate_content
publish_content
sync_published_vehicle
fetch_search_console
calculate_dashboard
```

Los trabajos deben ser idempotentes: ejecutarlos dos veces no puede duplicar vehículos, contenidos ni publicaciones.

---

## 7. Modelo de datos inicial

### Organization

```text
id
name
plan
status
created_at
```

### User

```text
id
organization_id
name
email
role
created_at
```

### Dealer

```text
id
organization_id
trade_name
legal_name
phone
whatsapp
email
city
province
website_url
tone
services
created_at
```

### Vehicle

```text
id
dealer_id
external_id
slug
brand
model
version
year
mileage
fuel
transmission
body_type
price_cash
price_financed
monthly_payment
location
features
photos
raw_data
status
opportunity_score
first_seen_at
last_seen_at
sold_at
created_at
updated_at
```

### ContentItem

```text
id
dealer_id
vehicle_id nullable
type
title
slug
meta_description
body
status
source_data_hash
ai_model
prompt_version
fact_check_report
published_url
published_at
updated_at
```

### Lead

```text
id
dealer_id
vehicle_id nullable
content_id nullable
type
name
phone
email
message
source
consent
status
created_at
```

### ImportRun

```text
id
dealer_id
source
status
rows_received
rows_created
rows_updated
rows_hidden
errors
started_at
finished_at
```

### AuditLog

```text
id
organization_id
user_id nullable
action
entity_type
entity_id
before_data
after_data
created_at
```

---

## 8. Seguridad y privacidad

- Separación estricta por organización.
- Autorización en cada endpoint.
- Cifrado de credenciales de integraciones.
- No guardar claves de WordPress en texto plano.
- Registro de acciones relevantes.
- Copias de seguridad.
- Eliminación y exportación de datos.
- Control de acceso por roles.
- Consentimiento en formularios de leads.
- No enviar datos personales a modelos de IA salvo necesidad justificada.
- No enviar documentación financiera al generador de contenidos.

Roles iniciales:

```text
owner
admin
editor
viewer
```

---

## 9. Planes comerciales del MVP

### Starter — 149 €/mes

- 1 web.
- Hasta 100 vehículos.
- 8 contenidos mensuales.
- Importación CSV.
- Publicación WordPress.
- Panel básico.

### Dealer — 249 €/mes

- Hasta 300 vehículos.
- 20 contenidos mensuales.
- Sincronización programada.
- SEO local.
- Google Search Console.
- Leads y WhatsApp.

### Growth — 399 €/mes

- Hasta 1.000 vehículos.
- Publicación automática.
- Contenido prioritario por oportunidad.
- Analytics avanzado.
- Integración FINEXT.
- Soporte prioritario.

La facturación debe limitar el consumo de IA, publicaciones y sincronizaciones según el plan.

---

## 10. Criterios de aceptación del MVP

El MVP se considera funcional cuando un concesionario puede:

1. Crear su cuenta.
2. Introducir sus datos comerciales.
3. Conectar WordPress.
4. Subir un CSV real.
5. Ver los vehículos normalizados.
6. Detectar errores de datos.
7. Seleccionar un vehículo prioritario.
8. Generar su ficha.
9. Ver el informe de validación factual.
10. Publicarlo como borrador.
11. Publicarlo en WordPress.
12. Abrir la URL publicada.
13. Recibir un lead de prueba.
14. Ver el lead en el panel.
15. Cambiar el precio del vehículo.
16. Volver a sincronizarlo.
17. Marcarlo como vendido.
18. Ver la recomendación de despublicación o sustitución.
19. Consultar las métricas básicas.

---

## 11. Orden obligatorio de construcción

### Sprint 1 — Base

- Monorepo.
- Autenticación.
- Organizaciones.
- Usuarios y roles.
- Base de datos.
- Diseño base del panel.

### Sprint 2 — Inventario

- Importador CSV.
- Mapeo de columnas.
- Normalización.
- Validación.
- Historial de importaciones.
- Panel de vehículos.

### Sprint 3 — IA de fichas

- AI Gateway.
- Plantillas de prompts.
- Generación de fichas.
- Validación factual.
- Estados de contenido.

### Sprint 4 — Publicación

- Conector WordPress.
- Borradores.
- Publicación.
- Actualización.
- Despublicación segura.

### Sprint 5 — SEO y enlaces

- Metadatos.
- Schema.
- Slugs.
- Enlaces internos.
- Páginas de modelo y categoría.

### Sprint 6 — Leads y medición

- Formularios.
- WhatsApp.
- Leads.
- Google Analytics.
- Search Console.
- Dashboard.

### Sprint 7 — Comercialización

- Planes.
- Límites.
- Stripe o proveedor de pago.
- Onboarding guiado.
- Logs y soporte.
- Documentación de usuario.

---

## 12. Reglas para los modelos de IA que construyan el software

Los modelos deben:

1. Leer este documento antes de modificar el proyecto.
2. No ampliar el alcance sin autorización explícita.
3. No introducir módulos de marketing no incluidos en el MVP.
4. No inventar integraciones.
5. No usar datos de prueba como si fueran datos reales.
6. Mantener separación multi-tenant.
7. Implementar validación de servidor, no solo de interfaz.
8. Mantener migraciones reproducibles.
9. Añadir logs para procesos de importación, IA y publicación.
10. Hacer idempotentes las colas y sincronizaciones.
11. No exponer claves ni secretos.
12. Escribir tests para importación, normalización, validación y publicación.
13. Documentar cada decisión que afecte al modelo de datos.
14. No cambiar una API pública sin compatibilidad o migración.
15. No marcar una tarea como terminada sin ejecutar las comprobaciones correspondientes.

### Formato obligatorio de cada tarea de desarrollo

Antes de editar:

```text
Objetivo:
Archivos que se modificarán:
Dependencias:
Riesgos:
Criterios de aceptación:
```

Después de editar:

```text
Cambios realizados:
Pruebas ejecutadas:
Resultado:
Limitaciones pendientes:
```

---

## 13. Prompt maestro para el agente de programación

Eres el agente principal de desarrollo de un SaaS B2B para compraventas de vehículos de ocasión. Debes construir el producto definido en `BABYLOVEGROWTH_COMPRAVENTAS_MASTER.md`.

Tu prioridad es implementar un MVP pequeño, estable y comercializable. El producto importa stock real, normaliza los datos, genera contenido SEO factual, lo publica en WordPress, crea llamadas a la acción y mide leads y resultados.

Antes de implementar cualquier cosa:

1. Lee este documento completo.
2. Inspecciona la estructura actual del repositorio.
3. Comprueba las reglas del proyecto.
4. Identifica qué partes ya existen.
5. Propón el cambio mínimo necesario.
6. No añadas funcionalidades fuera del alcance.

Cuando generes contenido con IA:

- Usa datos estructurados del vehículo.
- No inventes características.
- No publiques contenido con errores críticos.
- Registra el modelo y la versión del prompt.
- Conserva el informe de validación.

Cuando trabajes con inventario:

- Usa `external_id` como identificador estable.
- Haz las sincronizaciones idempotentes.
- Conserva el historial.
- No borres vehículos automáticamente.

Cuando trabajes con WordPress:

- Guarda el identificador remoto.
- Permite reintentos seguros.
- Registra errores.
- No dupliques publicaciones.

Cuando trabajes con multi-tenancy:

- Cada consulta debe estar limitada por `organization_id` o `dealer_id`.
- Nunca confíes únicamente en filtros del frontend.
- Comprueba permisos en el backend.

No declares una funcionalidad terminada si no has probado el caso feliz, los datos inválidos y la repetición de la operación.

---

## 14. Decisión de producto final

La primera versión no debe intentar ser una plataforma general de marketing. Debe resolver una única promesa muy concreta:

> Un concesionario sube o conecta su stock y recibe automáticamente contenido SEO útil, publicado en su web, enlazado con sus vehículos y preparado para generar contactos.

Todo lo que no ayude directamente a cumplir esa promesa queda fuera del MVP.
