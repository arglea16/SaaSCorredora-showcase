# SaaSCorredora — Plataforma de Gestión de Corretaje de Seguros

> Una plataforma SaaS multi-tenant que permite a los corredores de seguros gestionar clientes, pólizas, renovaciones y documentos de varias corredurías desde un solo sistema.

🇬🇧 [Read in English](README.md)

> **Nota:** Este repositorio es una presentación del proyecto. El código fuente es propietario y privado.


![Panel principal](docs/screenshots/dashboard.png.png)
![Panel principal](docs/screenshots/dashboard2.png.png)
![Pólizas](docs/screenshots/policies.png.png)
![Pólizas](docs/screenshots/policies2.png.png)
![Calendario](docs/screenshots/calendar.png.png)
![Calendario](docs/screenshots/calendar2.png.png)
![Recordatorio](docs/screenshots/recordatorio.png.png)
![Clientes](docs/screenshots/clientes.png.png)

## El problema

Los corredores de seguros llevan el control de muchos clientes, pólizas y fechas de vencimiento, a menudo entre hojas de cálculo, archivos en papel y mensajes de chat. Olvidar una renovación significa perder un cliente, y cada correduría necesita que sus datos estén totalmente separados de los demás.

## Qué hace

- **Gestión de clientes y pólizas:** registros centralizados de clientes, pólizas, aseguradoras y tipos de seguro.
- **Renovaciones y calendario de vencimientos:** vista de los próximos vencimientos y seguimiento de renovaciones.
- **Recordatorios automáticos:** generación diaria de recordatorios para las pólizas próximas a vencer, con notificaciones push a los usuarios.
- **Gestión de documentos:** carga y almacenamiento de PDFs de pólizas por correduría.
- **Extracción automática de datos desde PDFs de pólizas:** un microservicio independiente en Python lee el texto del PDF y modelos de lenguaje extraen los campos clave, con un proveedor alternativo si el primero falla.
- **Roles y permisos:** tres niveles de acceso por correduría (administrador, agente y visor de solo lectura).
- **Planes de suscripción:** niveles de funciones (Basic, Pro, Enterprise) que habilitan capacidades como reportes, varios usuarios y acceso por API.
- **Panel de superadministrador:** gestión de todas las corredurías registradas desde un solo lugar.
- **Respaldos automáticos:** copias diarias de la base de datos central y de la de cada correduría en almacenamiento en la nube.

## Aspectos destacados de la arquitectura

- **Multi-tenancy con una base de datos por cliente.** Cada correduría tiene su propia base de datos aislada y su propio subdominio, con una base central que registra los clientes y sus dominios. Esto mantiene los datos separados y facilita los respaldos por cliente.
- **Microservicio para la extracción de PDFs.** La extracción con IA corre como un servicio independiente en Python, de modo que la aplicación principal se mantiene simple y la lógica de extracción puede evolucionar por separado.
- **Tareas programadas en segundo plano.** Tareas diarias actualizan las pólizas vencidas, generan recordatorios y ejecutan respaldos para todos los clientes.
- **Control de acceso basado en roles** aplicado por cliente, más una autenticación separada para el superadministrador.

## Tecnologías

| Área | Tecnología |
|---|---|
| Backend | PHP, Laravel |
| Base de datos | MySQL |
| Multi-tenancy | stancl/tenancy |
| Roles y permisos | spatie/laravel-permission |
| Frontend | TailwindCSS, Flowbite |
| Notificaciones push | Firebase Cloud Messaging |
| Almacenamiento de archivos y respaldos | Cloudflare R2 |
| Servicio de extracción de PDFs | Python, FastAPI, pdfplumber |
| Extracción con IA | APIs de modelos de lenguaje con proveedor alternativo |
| Entorno local | Docker (Laravel Sail) |
| Alojamiento y entrega | Servidor Linux, Nginx, Cloudflare |

## Mi rol

Desarrollador individual: diseñé y construí el sistema de principio a fin, incluyendo el modelo de datos, la arquitectura multi-tenant, el backend, la interfaz, la integración de extracción de PDFs, las tareas programadas y el despliegue en producción.

## Retos que resolví

- Aislar los datos de cada correduría manteniendo un solo código base y un administrador central.
- Ejecutar de forma automática tareas programadas y respaldos para todos los clientes.
- Convertir PDFs de pólizas no estructurados en datos estructurados de forma confiable, con alternativa cuando falla un proveedor de IA.
- Mantener permisos consistentes entre roles y planes de suscripción.

## Estado

<!-- Edita esta línea: por ejemplo "En producción con usuarios reales" / "Terminado, pendiente de lanzamiento" -->
Pendiente de lanzamiento.

## Contacto

- LinkedIn: []
- Correo: [developer.sebastian16@gmail.com]

## Licencia

Propietaria. El código fuente no es público.
