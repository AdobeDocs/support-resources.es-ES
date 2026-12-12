---
title: Preguntas frecuentes sobre Adobe Commerce en la infraestructura en la nube
description: Encuentre respuestas a preguntas comunes sobre Adobe Commerce en la infraestructura en la nube, incluidas actualizaciones de servicios, mantenimiento, copias de seguridad, escalado y asistencia.
feature: Support, Roles/Permissions, Tools and External Services, Admin Workspace, Iaas, Marketing Tools
feature-set: Commerce
solution: Commerce
TQID: 'https://experienceleague.adobe.com/VIaRuZRC8RszH4aBY7aa9zuS6JfdP-NwG859kUOcEGM'
product_v2:
  - id: d0a3eab4-7b10-4d96-a71e-6c0f8e7b7c87
    internal-label: CX Enterprise
feature_v2:
  - id: 1e0ea71a-a210-5748-9b0f-c02c2ef6a746
    internal-label: Workflows
  - id: 498495a2-cf39-51d9-b3fa-0013e205931b
    internal-label: Marketing
  - id: 68e23950-998e-54c9-b633-64f802aa0fea
    internal-label: Migration
  - id: c9e8aacc-3520-5f37-83f1-3025bd0e798b
    internal-label: Database
  - id: fdbb8fc9-ffa3-4b86-88fe-aa4c5a3e1bc6
    internal-label: Administration
subfeature_v2:
  - id: b75843fa-0a67-4a44-a6b1-cc627b0481dc
    internal-label: Support
  - id: f1299f18-ec4b-4531-b2a2-df3b94ff9a68
    internal-label: User management
topic_v2:
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: dd7253dcf6809b75380f20a86c8ef5a279f77944
workflow-type: tm+mt
source-wordcount: '4507'
ht-degree: 0%
---

## Preguntas frecuentes sobre Adobe Commerce en la infraestructura en la nube

Encuentre respuestas a preguntas comunes sobre actualizaciones de servicios, mantenimiento, capacidad y conectividad para Adobe Commerce en la infraestructura en la nube. Los requisitos y el tiempo de inactividad potencial varían según el proyecto, el entorno y el cambio solicitado. Antes de realizar cambios, confirme con la asistencia de Adobe Commerce cualquier periodo de mantenimiento necesario y los pasos siguientes.

### &#x200B;1. Solicitud y programación de cambios

#### ¿Cómo puedo solicitar una instalación o actualización de servicio?

Para Ensayo y producción profesionales, envíe un ticket de asistencia de Adobe Commerce con:

- Su proyecto y entorno.
- El servicio que se va a cambiar, como MariaDB, Redis/Valkey, OpenSearch o RabbitMQ, y la versión solicitada.
- Archivos de configuración del proyecto actualizados.
- Para la producción, su ventana de mantenimiento preferida en UTC.

Adobe gestiona el cambio en la infraestructura. Su equipo debe actualizar `.magento/services.yaml` y `.magento.app.yaml` según sea necesario e implementar la configuración del proyecto para que el cambio surta efecto.

Consulte [Configurar servicios](https://experienceleague.adobe.com/es/docs/commerce-on-cloud/user-guide/configure/service/services-yaml).

#### ¿Puedo programar un cambio de servicio de ensayo profesional por adelantado?

No. Los cambios de ensayo de Pro se gestionan bajo demanda y no se programan con antelación, como en el caso de la producción.

#### ¿Con cuánto tiempo de antelación se necesita una actualización del servicio Pro Production?

Avisar a Adobe Infrastructure con un aviso mínimo de 48 horas laborables.

- Solicite su ventana de mantenimiento preferida en UTC.
- Espere a la confirmación final del Soporte de Adobe antes de considerar el cambio programado.
- Adobe recomienda el modo de mantenimiento durante el cambio.

Consulte [Prácticas recomendadas de servicios de actualización](https://experienceleague.adobe.com/es/docs/commerce-operations/implementation-playbook/best-practices/maintenance/update-services).

### &#x200B;2. Actualizaciones de servicios y responsabilidades de la aplicación

#### ¿Qué actualiza Adobe y qué actualiza mi equipo?

Adobe actualiza servicios de infraestructura como MariaDB, Valkey/Redis, OpenSearch y RabbitMQ en Pro Staging and Production. Para las actualizaciones de la versión del servicio, actualice también `.magento/services.yaml` con las versiones de destino. En Ensayo y producción de Pro, cambiar este archivo por sí solo no aplica el cambio de versión del servicio. Consulte el [.magento/services.yaml ejemplo](https://github.com/magento/magento-cloud/blob/master/.magento/services.yaml). Su equipo administra la versión de PHP a través de `.magento.app.yaml` y las dependencias del Compositor a través de `composer.json` y `composer.lock`, incluidas las actualizaciones de dependencias. Su equipo también es responsable de actualizar la aplicación y las extensiones de Commerce e implementar los cambios necesarios en la configuración de la aplicación y el proyecto.

Antes de actualizar un servicio en Producción, pruebe la actualización en un entorno que no sea de producción, como Pro Staging.

#### ¿Se pueden actualizar varios servicios a la vez?

Sí. Varios servicios, como MariaDB, Redis/Valkey, OpenSearch y RabbitMQ, se pueden actualizar en una ventana de mantenimiento de producción.

- El orden depende de la compatibilidad de versiones.
- Algunas actualizaciones de bases de datos requieren primero una actualización del sistema operativo.
- Pruebe el cambio combinado en Pro Staging y, a continuación, confirme el plan de producción y la ventana de mantenimiento con el Soporte de Adobe.

Consulte [Actualizar la versión de Commerce](https://experienceleague.adobe.com/es/docs/commerce-on-cloud/user-guide/develop/upgrade/commerce-version).

#### ¿Puedo actualizar los servicios en Pro Integration yo mismo?

Sí. Las actualizaciones de servicios en Pro Integration son de autoservicio.

1. Actualizar las versiones del servicio en `.magento/services.yaml`.
1. Realice los cambios necesarios en `.magento.app.yaml`.
1. Confirme e implemente los cambios en ese entorno de integración.

Utilice versiones de servicio compatibles con su versión de Adobe Commerce.

#### ¿Conservará una actualización de RabbitMQ los mensajes en cola?

No. No se garantiza que los mensajes pendientes sobrevivan a una actualización de RabbitMQ, y es posible que haya que volver a crear las colas mismas. Antes de la actualización, deje que los consumidores terminen de procesar para que las colas estén vacías y, a continuación, habilite el modo de mantenimiento y detenga cron para que no se añadan nuevos mensajes. Después de la actualización, vuelva a implementar el entorno para volver a crear las colas y, a continuación, confirme que los consumidores están ejecutando y procesando los mensajes de nuevo.

#### ¿Conservará una actualización de OpenSearch los datos de búsqueda?

Los datos del producto y del catálogo son seguros porque se almacenan en la base de datos de Commerce, no en OpenSearch. Sin embargo, los índices de búsqueda no se transfieren de forma fiable y deben reconstruirse con una reindexación completa después de la actualización. Hasta que finalice el reíndice, es posible que los productos no aparezcan en los resultados de búsqueda y categoría, por lo que debe programar la actualización y reindexar durante las horas de menor actividad. El tiempo de reindexación depende del tamaño del catálogo, desde minutos en el caso de los catálogos pequeños hasta unas pocas horas en el de los grandes.

Consulte [Configurar el servicio OpenSearch](https://experienceleague.adobe.com/es/docs/commerce-on-cloud/user-guide/configure/service/opensearch).

#### ¿Se conservarán mis sesiones y mi caché al pasar de Redis a Valkey?

No. Considere el conmutador como la creación de una nueva caché. No se garantiza que se mantengan la caché y los datos de sesión existentes, y los usuarios cierran la sesión después de la migración. Planifique el cambio para una ventana de poco tráfico.

Consulte [Configurar el servicio Valkey](https://experienceleague.adobe.com/es/docs/commerce-on-cloud/user-guide/configure/service/valkey).

### &#x200B;3. Tiempo de inactividad y preparación de actualizaciones

#### ¿Se garantiza cero tiempo de inactividad?

No. Adobe no garantiza que no haya tiempo de inactividad durante las actualizaciones del servicio. Planifique una ventana de mantenimiento que permita tiempo para el cambio, la implementación, la reindexación necesaria y la validación.

#### ¿Quién debe estar disponible durante una actualización de producción?

Un ingeniero de su equipo o socio de implementación debe permanecer en línea y disponible durante toda la ventana de actualización de producción programada para coordinarse con el soporte de Adobe, habilitar el modo de mantenimiento e implementar según sea necesario, y validar los flujos de trabajo empresariales y de aplicaciones críticos. Programar durante un período de poco tráfico o activar el modo de mantenimiento no reemplaza este requisito.

Ver [Disponibilidad del cliente durante las actualizaciones](https://experienceleague.adobe.com/es/docs/commerce-on-cloud/user-guide/develop/upgrade/commerce-version#customer-availability-during-upgrades).

#### ¿Seguirán estando disponibles la tienda y el administrador?

Para los cambios de servicio planificados, habilite el modo de mantenimiento antes de que comience el trabajo, según se coordina con el Soporte de Adobe. Mientras el modo de mantenimiento esté habilitado, los clientes no podrán acceder a la tienda. El acceso de administrador también puede verse afectado por los reinicios o implementaciones del servicio. Confirme el impacto esperado con el Soporte de Adobe. Después del cambio, valide la tienda, el administrador y los flujos de trabajo críticos antes de desactivar el modo de mantenimiento.

#### ¿Cuánto tiempo tardará una actualización del servicio?

No hay una duración de actualización garantizada. Las siguientes estimaciones pueden ayudarle a planificar:

- **Copia de seguridad de la base de datos:** aproximadamente de 30 minutos a 1,5 horas, dependiendo del tamaño de la base de datos.
- **Una actualización del servicio de producción, como MariaDB:** aproximadamente de 1 a 1,5 horas en modo de mantenimiento.
- **Un cambio de servicio combinado que involucre a MariaDB, Redis/Valkey, OpenSearch y RabbitMQ:** puede tardar varias horas en una ventana de mantenimiento. Su equipo gestiona cualquier cambio de versión de PHP, actualizaciones de dependencia del Compositor, actualizaciones de aplicaciones y extensiones de Commerce, y cambios de configuración de proyecto necesarios, coordinando la implementación con el cambio de servicio.
- **Actualización del sistema operativo, si es necesaria:** aproximadamente 1 hora por nodo. Es posible que el modo de mantenimiento deba iniciarse entre 2 y 3 horas antes.

Son estimaciones, no garantías. Utilice el tiempo de la actualización de Ensayo para planificar la producción. Las actualizaciones del servicio de producción deben notificarse con antelación; consulte los [requisitos de programación](#how-much-notice-is-needed-for-a-pro-production-service-upgrade) anteriores.

#### ¿Qué debo hacer después de una actualización de servicio?

Asegúrese de que `.magento/services.yaml` refleje las versiones actualizadas del servicio y de que `.magento.app.yaml` contenga cualquier cambio necesario en la relación o configuración de la aplicación. Si ya ha actualizado estos archivos para la solicitud de actualización, compruebe que coinciden con el cambio completado.

Implemente el entorno después de que Adobe complete el cambio de servicio, incluso si la versión de la aplicación de Commerce no ha cambiado. Para OpenSearch, planifique una reindexación completa. Para RabbitMQ, vuelva a implementar para reiniciar las colas de mensajes. A continuación, pida a su equipo que pruebe los flujos de trabajo de tienda, administración y aplicaciones críticas antes de considerar que la actualización se ha completado.

Consulte [Actualizar la versión de Commerce](https://experienceleague.adobe.com/es/docs/commerce-on-cloud/user-guide/develop/upgrade/commerce-version).

### &#x200B;4. Mantenimiento del sistema operativo

Esta sección describe el proceso de mantenimiento del sistema operativo de la infraestructura en la nube estándar. Los clientes de AMS siguen un proceso diferente, en vigor desde mayo de 2026. Algunos proyectos de Ultimate pueden seguir el proceso de AMS por excepción; esto es específico del proyecto y no se debe asumir. Confirme el proceso, la programación y la cronología aplicables para su proyecto con el Soporte de Adobe Commerce.

#### ¿Cómo se gestionan las actualizaciones del sistema operativo?

En el proceso estándar, Adobe realiza actualizaciones rutinarias del sistema operativo, paquetes dependientes del sistema operativo, servicios menores y seguridad. El tiempo y el aviso por adelantado dependen del proceso y el entorno aplicables; el Soporte de Adobe confirma la ventana de mantenimiento del proyecto.

- Las actualizaciones de ensayo y producción se programan por separado.
- La duración de la actualización depende del proceso, la configuración del proyecto y el tamaño del clúster aplicables. El soporte de Adobe confirmará la estimación del proyecto.
- La duración total depende del tamaño del clúster.

#### ¿Se me notificará acerca de una actualización del sistema operativo?

El propietario de la cuenta de Cloud recibe una notificación por correo electrónico avanzada. El tiempo de espera de la notificación aplicable depende de la oferta y el entorno; confirme el aviso esperado y las comunicaciones de finalización con el Soporte de Adobe.

#### ¿Puedo omitir o volver a programar una actualización del sistema operativo?

Se requiere mantenimiento rutinario. Si la fecha propuesta presenta un conflicto, póngase en contacto con el Soporte técnico de Adobe para discutir si hay una programación diferente disponible; las opciones dependen del proceso aplicable y no están garantizadas.

#### ¿Qué paquetes se actualizan?

Por motivos de seguridad, Adobe no comparte los detalles específicos del paquete. Todas las actualizaciones se validan según los requisitos del sistema de Adobe Commerce.

Consulte [Requisitos del sistema](https://experienceleague.adobe.com/es/docs/commerce-operations/installation-guide/system-requirements).

### &#x200B;5. Copias de seguridad y recuperación

#### ¿Se puede revertir una actualización de servicio bajo demanda?

Una reversión o un descenso de categoría no es estándar y se considera un último recurso. Adobe revisa si es técnicamente factible y adecuado después de evaluar los riesgos y el plan de recuperación; envíe un ticket de asistencia para discutir las opciones. Un servicio de base de datos degradado se inicia vacío, por lo que el equipo debe restaurar los datos desde una copia de seguridad o un volcado de la base de datos creada por el cliente. Antes de realizar la actualización, cree y valide las copias de seguridad de la base de datos y del código, y habilite el modo de mantenimiento en coordinación con el Soporte técnico de Adobe.

Ver [Copia de seguridad (instantánea) en la nube: preguntas frecuentes](https://experienceleague.adobe.com/es/docs/commerce-knowledge-base/kb/faq/backup-snapshot-on-cloud-faq#preparing-for-an-upgrade).

#### ¿Cómo se crea un backup manual?

Para la integración de Starter y Pro, cree una copia de seguridad manual desde la consola en la nube o una instantánea desde la CLI de la nube. Debe tener un [rol de administrador](https://experienceleague.adobe.com/es/docs/commerce-on-cloud/user-guide/project/user-access) para el entorno. Una copia de seguridad manual se puede restaurar en un plazo de siete días.

Para Ensayo y Producción Pro, cree un volcado de base de datos cuando necesite una copia de seguridad manual de base de datos independiente. Su equipo es responsable de la creación y restauración de los volcados de base de datos; Adobe/Platform no realiza estas operaciones de volcado/restauración administradas por el cliente. Consulte [Hacer una copia de seguridad de la base de datos](https://experienceleague.adobe.com/es/docs/commerce-on-cloud/user-guide/develop/storage/database-dump).

También puede realizar copias de seguridad del código directamente en los clústeres de ensayo y producción de Pro. El comando siguiente crea un archivo comprimido en `var/support` a partir de las rutas de acceso de aplicación y proyecto enumeradas, al tiempo que excluye `pub/media`. No realiza una copia de seguridad de la base de datos; cree un volcado de base de datos independiente cuando sea necesario. Revise las rutas y exclusiones incluidas para su proyecto antes de depender del archivo. Ejecute el comando en el terminal, ajustándolo para las carpetas o rutas que desee incluir o excluir:

```bash
mkdir -p var/support
/usr/bin/nice -n 15 /bin/tar -czhf var/support/code-$(date +"%Y%m%d%H%M%p").tar.gz app bin composer.* dev lib pub/*.php pub/errors setup vendor --exclude='pub/media'
```

Consulte [Administración de copias de seguridad](https://experienceleague.adobe.com/es/docs/commerce-on-cloud/user-guide/develop/storage/snapshots).

#### ¿Cómo puedo solicitar la restauración desde una copia de seguridad automática?

Cuando haya una copia de seguridad de recuperación ante desastres disponible para ensayo o producción de Pro, abra un caso de asistencia de Adobe Commerce para solicitar la recuperación. Incluya el ID de proyecto, el entorno, la fecha y hora de la copia de seguridad solicitadas en UTC y el motivo de la recuperación. El Soporte de Adobe revisará la solicitud, confirmará los detalles de copia de seguridad disponibles y coordinará la recuperación. Estos backups de recuperación ante desastres no sustituyen a los backups validados previos a la actualización.

#### ¿Cuánto tiempo tarda una copia de seguridad o restauración de la base de datos?

El tiempo necesario para volcar una base de datos depende del tamaño y el entorno de la misma. Programe los volcados de producción durante las horas de menor actividad y permita tiempo suficiente para la finalización. Durante un volcado, la aplicación se coloca en modo de mantenimiento, los consumidores en cola se detienen y los trabajos cron se desactivan. Planee mantener estas funciones en pausa hasta que se complete el volcado.

Para las restauraciones manuales de instantáneas aptas, Experience League proporciona ejemplos que van desde aproximadamente una hora para una base de datos de 60 GB a cinco horas para una base de datos de más de 200 GB. Son estimaciones de restauración, no garantías, y la restauración manual de instantáneas no está disponible para Ensayo o Producción Pro.

Consulte [Hacer una copia de seguridad de la base de datos](https://experienceleague.adobe.com/es/docs/commerce-on-cloud/user-guide/develop/storage/database-dump).

### &#x200B;6. Capacidad, almacenamiento y escalado automático

#### Mi entorno de integración es lento. ¿Puedo aumentar su capacidad?

Si utiliza un entorno de integración Pro de tamaño estándar, puede solicitar una actualización a la integración mejorada a través del soporte de Adobe Commerce.

La integración mejorada proporciona más recursos, pero es posible que no resuelva todos los problemas de rendimiento. El beneficio depende de los requisitos de recursos de la aplicación. Para ver las prácticas de rendimiento del entorno de integración, consulte [Directrices del entorno de integración](https://experienceleague.adobe.com/es/docs/commerce-cloud-service/user-guide/architecture/starter-architecture?lang=en#integration-environment).

Consulte [Solicitud de mejora del entorno de integración](https://experienceleague.adobe.com/es/docs/experience-cloud-kcs/kbarticles/ka-27242).

#### ¿Qué es un aumento para Ensayo y producción profesional?

El proceso de aumento descrito aquí se aplica a la capacidad del clúster de ensayo y producción de Pro. Para la integración de Pro, utilice la solicitud de integración mejorada descrita anteriormente. Un aumento de tamaño aumenta la vCPU y el tamaño de un clúster existente; no agrega nodos. Las conversiones más grandes necesitan una aprobación adicional antes de que Adobe pueda realizar el cambio, lo que puede añadir tiempo, por lo que debe enviar la solicitud lo antes posible.

#### ¿Cómo puedo solicitar un aumento temporal de vCPU?

Envíe un ticket de asistencia técnica con:

- El entorno.
- El tamaño objetivo, si se conoce.
- La fecha y hora de inicio y finalización en UTC.

Adobe programa el aumento y el retorno al tamaño original, y le pide que confirme.

#### ¿Cómo me preparo para un pico de tráfico de vacaciones o de temporada?

Solicite capacidad adicional mucho antes del evento. Envíe un ticket de asistencia con la capacidad de destino solicitada en vCPU o tamaño de clúster, el entorno y las fechas y horas de inicio y finalización solicitadas en UTC. Incluya los detalles de tráfico y evento esperados para ayudar a Adobe a evaluar la solicitud. Adobe coordina y aplica el aumento temporal y, a continuación, programa el retorno a la capacidad original. El aumento utiliza su capacidad de uso adicional con licencia.

Un aumento de capacidad planificado se gestiona como una solicitud P2, no como una solicitud P1. Si necesita ampliar el aumento, solicite una fecha de finalización posterior antes de que se alcance la fecha de finalización existente.

#### ¿Cómo habilito el escalado automático?

La disponibilidad depende de la arquitectura:

- **Escalado automático horizontal** agrega o quita nodos web. Requiere arquitectura escalada, disponible para clústeres Pro 48 o superiores.
- **Escalado automático vertical** cambia el tamaño de los nodos existentes. Está disponible en arquitectura estándar Pro y Scaled.

Para solicitar la habilitación, envíe un vale de soporte técnico con el motivo de contacto **Solicitud de cambio de infraestructura**. Adobe permite el escalado automático en Ensayo primero para pruebas de carga y, a continuación, en Producción en una fecha y hora acordadas.

Una vez habilitado el escalado automático, el tráfico saliente procede de las direcciones IP del nodo de servicio. Actualice las listas de permitidos de terceros según corresponda. Continúe solicitando capacidad antes de los eventos de alto tráfico planeados.

Consulte [Arquitectura escalada](https://experienceleague.adobe.com/es/docs/commerce-on-cloud/user-guide/architecture/scaled-architecture) y [Escalado automático](https://experienceleague.adobe.com/es/docs/commerce-on-cloud/user-guide/architecture/autoscaling).

#### ¿Cuánto tiempo tarda la habilitación del escalado automático horizontal y qué déclencheur?

El escalado automático horizontal requiere una arquitectura escalada, disponible para clústeres Pro 48 o superiores. Solicite la habilitación al Soporte de Adobe Commerce.

La activación suele tardar entre 1 y 2 días hábiles. Adobe lo habilita en Ensayo primero para la prueba de carga y luego coordina la habilitación de producción con usted.

Una vez activado:

- **Nodos agregados:** CPU/núcleos en todos los nodos web activos tienen una capacidad del 75% durante 1 minuto y el tráfico aumenta un 20% durante 5 minutos consecutivos.
- **Nodos eliminados:** CPU/núcleos en todos los nodos web activos cargados al 60% durante 20 minutos. Los nodos se eliminan en el orden en que se agregaron.

Los nuevos nodos no están disponibles inmediatamente después de activarse un evento de escalado. Para los picos de tráfico planificados, solicite capacidad antes del evento en lugar de depender del escalado automático para reaccionar.

#### ¿Cómo se aumenta el almacenamiento en disco o en base de datos?

El proceso de solicitud depende del entorno:

- **Ensayo y producción de Pro:** envía un vale de soporte con el entorno, el servicio (por ejemplo, MySQL) y el almacenamiento adicional necesario.
- **Integración e inicio:** la asignación de disco se administra en la configuración del proyecto.

Compruebe primero el almacenamiento contratado:

- **Dentro de su asignación contratada:** no se necesita más aprobación.
- **Más allá de la asignación contratada:** se aplica un costo adicional, y el equipo de la cuenta debe ayudar a aprobar el aumento.

Los aumentos sucesivos de disco pueden estar sujetos a un período de reutilización de AWS. Confirme el tiempo con la asistencia de Adobe antes de solicitar otro aumento.

Ver [Administrar espacio en disco](https://experienceleague.adobe.com/es/docs/commerce-on-cloud/user-guide/develop/storage/manage-disk-space).

### &#x200B;7. Dominios y certificados

#### ¿Cómo se añade un dominio?

Envíe un ticket de asistencia técnica con sus nombres de dominio y entorno. En Producción, acuerde la fecha, la hora y la zona horaria, y especifique si el dominio antiguo debe permanecer activo para la reversión.

Una vez que Adobe agregue el dominio, configure DNS con el tipo de registro necesario para cada nombre de host. No se necesitan ambos tipos de registro para el mismo nombre de host:

- **Subdominio, como `www.example.com`:** utiliza un registro CNAME que señala a `prod.magentocloud.map.fastly.net`.
- **Apex o dominio raíz, como `example.com`:** usan registros A que apuntan a `151.101.1.124`, `151.101.65.124`, `151.101.129.124` y `151.101.193.124`.

Si está configurando tanto el dominio Apex como un subdominio, configure el registro adecuado para cada uno. Si la zona DNS tiene una directiva CAA restrictiva, debe permitir que Let&#39;s Encrypt emita el certificado.

Ver [Lista de comprobación de inicio](https://experienceleague.adobe.com/es/docs/commerce-on-cloud/user-guide/launch/checklist).

#### ¿Cuánto tiempo tarda el aprovisionamiento de certificados SSL?

Adobe proporciona un certificado Let&#39;s Encrypt validado por el dominio para los entornos Pro Staging, Pro Production y Starter Production. La validación del dominio y el aprovisionamiento de certificados pueden tardar hasta 12 horas después de que se establezcan los registros DNS necesarios. Adobe recomienda completar las actualizaciones de DNS varios días antes del inicio.

Para un dominio de producción que aún no está activo, solicite los registros CNAME de desafío ACME al servicio de asistencia de Adobe y agréguelos a DNS por adelantado. Esto permite a Adobe validar la propiedad del dominio y preparar el certificado antes de enrutar el tráfico en directo al dominio de producción. Coordine el cambio final de DNS y el tiempo de inicio con Asistencia técnica, y confirme la preparación del certificado antes de dirigir el tráfico de producción.

Si la validación del certificado falla, compruebe que los registros DNS coinciden con los valores proporcionados por Adobe. Si la zona DNS tiene una directiva CAA restrictiva, confirme que permite Let&#39;s Encrypt.

Ver [preguntas frecuentes sobre certificados SSL (TLS)](https://experienceleague.adobe.com/es/docs/commerce-knowledge-base/kb/how-to/ssl-tls-certificates-for-magento-commerce-cloud-faq).

#### ¿Puedo utilizar mi propio certificado SSL?

Sí. Obtenga el certificado de su proveedor SSL utilizando una CSR para su dominio.

Cargue los archivos de certificado mediante SFTP a una carpeta de servidor que no sea accesible desde la web, como `var/ssl`, y proporcione la ruta de archivo en un ticket de asistencia.

No adjunte archivos de certificado al ticket. Los archivos adjuntos a un ticket se consideran comprometidos.

- **Instalación:** por lo general en el plazo de aproximadamente un día laborable, sin tiempo de inactividad planificado.
- **Renovación:** renovar más de 30 días antes de la caducidad. De lo contrario, la automatización de Adobe reemplaza el certificado personalizado con un certificado Let&#39;s Encrypt.
- **Certificados comodín:** solo se admiten como certificados personalizados.

Consulte [Información de caducidad del certificado SSL personalizado](https://experienceleague.adobe.com/es/docs/commerce-knowledge-base/kb/troubleshooting/miscellaneous/custom-ssl-certificate-expiration-information).

### &#x200B;8. Acceso y conectividad

#### ¿Puedo obtener un usuario de base de datos de solo lectura?

Sí, para ensayo y producción profesionales. Envíe un ticket de asistencia con el entorno y el uso previsto.

#### ¿Dónde puedo encontrar mis direcciones IP de salida para una lista de permitidos de terceros?

Depende del entorno. Para la integración, use las direcciones IP regionales publicadas en [direcciones IP regionales](https://experienceleague.adobe.com/es/docs/commerce-on-cloud/user-guide/project/regional-ip-addresses). Para Ensayo y producción de Pro, el tráfico saliente puede utilizar direcciones de nodo o salida basada en NAT a través de nodos principales o de servicio, según la arquitectura del proyecto. Solicite al servicio de asistencia de Adobe que confirme las direcciones IP salientes aplicables a su entorno antes de actualizar listas de permitidos de terceros. Si el escalado automático está habilitado, confirme si también se requieren direcciones IP de nodo de servicio. Si necesita ayuda, abra un caso de asistencia.

#### ¿Por qué aparecen errores 403 en el administrador?

Una respuesta 403 prohibida significa que la solicitud se entendió, pero se denegó el acceso. El estado por sí solo no identifica qué capa denegó la solicitud; entre los posibles orígenes se incluyen la aplicación, los controles de autenticación o autorización, las reglas de CDN/WAF u otra capa de plataforma. No trate el estado solo como evidencia de un problema de Fastly ACL. Si la causa no está clara, envíe un caso de soporte con el entorno, la URL afectada, la hora de la solicitud y cualquier ID de solicitud o correlación.

#### ¿Cómo configuro AWS PrivateLink?

Envíe un ticket de asistencia técnica con su ID de proyecto, ID de cuenta de AWS, nombre del servicio de punto de conexión y los puertos que necesita (por ejemplo, 3306 para MySQL). Adobe y su equipo completan cada lado de la conexión y, a continuación, acepta la conexión pendiente. La configuración suele tardar unos días hábiles. Para conocer los requisitos previos y los detalles de configuración, consulte [Servicio PrivateLink](https://experienceleague.adobe.com/es/docs/commerce-on-cloud/user-guide/develop/privatelink-service).

#### ¿Cómo obtengo acceso a New Relic?

El propietario de la cuenta de New Relic del proyecto concede acceso. La adición al proyecto en la nube no proporciona automáticamente acceso a New Relic.

Pida al propietario de la cuenta que le añada en **Administración** > **Administración de usuarios** en New Relic.

- **Varias cuentas:** use el conmutador de cuentas para seleccionar la cuenta correcta. Ver [Se encontraron varias cuentas al iniciar sesión](https://knowledge.newrelic.com/s/article/Multiple-Accounts-Found-when-logging-in).
- **No se encontró Nerdlet:** Es posible que la aplicación no esté habilitada o que el usuario solo tenga acceso Básico.
- **El proyecto no está configurado o el propietario de la cuenta no puede obtener acceso a él:** póngase en contacto con el asesor técnico del cliente de Adobe (CTA) o envíe un vale de soporte técnico para obtener ayuda sobre la configuración.

Consulte [No se puede acceder a New Relic en el proyecto de Adobe Commerce Cloud](https://experienceleague.adobe.com/es/docs/commerce-knowledge-base/kb/troubleshooting/miscellaneous/cannot-access-new-relic-for-adobe-commerce-cloud-account).

#### ¿Puedo obtener acceso sudo o root, o las contraseñas del servidor?

No. Los entornos de nube son una infraestructura administrada y el acceso está limitado a los permisos del usuario del proyecto. Si una tarea parece necesitar un acceso elevado, envíe un ticket de asistencia en el que se describa dicha tarea y Adobe le aconsejará sobre el método admitido.

#### ¿Puede un tercero sin un usuario del proyecto obtener acceso SSH?

No. El acceso SSH requiere un usuario de proyecto con una función en el entorno. Si un proveedor solo necesita transferir archivos, utilice sFTP.

Consulte [Conexiones seguras](https://experienceleague.adobe.com/es/docs/commerce-on-cloud/user-guide/develop/secure-connections).

#### ¿Por qué no puedo conectarme a través de SSH?

Compruebe que se agrega el usuario al proyecto con un rol en ese entorno y que se ha configurado la autenticación de varios factores. Si acaba de añadir la clave SSH o el usuario, vuelva a implementar el entorno.

Ver [Acceso SSH denegado después de agregar el usuario o la clave SSH](https://experienceleague.adobe.com/es/docs/experience-cloud-kcs/kbarticles/ka-34043).

### &#x200B;9. Correo electrónico (SendGrid)

#### ¿Cómo configuro el envío de correo electrónico para mi dominio?

Envíe un ticket de asistencia técnica con el dominio de envío y la dirección &quot;de&quot;. Para Ensayo y producción profesional, Adobe proporciona registros DNS (DKIM y SPF) para agregar. Cada entorno necesita sus propios registros.

#### Los correos electrónicos no llegan. ¿Qué debería comprobar?

Para la integración y el ensayo inicial, usa la configuración de **Habilitar correos electrónicos salientes** de la consola de Cloud: abre el proyecto, ve a **Entornos**, selecciona el entorno, abre **Configurar entorno** y marca la opción. Esta configuración no controla el ensayo o la producción de Pro, donde el correo electrónico saliente está habilitado de forma predeterminada; es posible que Cloud Console no refleje su estado real. Si necesita confirmar el estado de Pro, póngase en contacto con el Soporte técnico de Adobe Commerce. Consulte [Configurar correos electrónicos salientes](https://experienceleague.adobe.com/es/docs/commerce-on-cloud/user-guide/project/outgoing-emails). Compruebe que la dirección del remitente utiliza un dominio de su propiedad y que los registros DNS del dominio del remitente están correctamente configurados. Para Ensayo y producción de Pro, confirme que todos los registros de autenticación SendGrid proporcionados por la asistencia técnica se publican en DNS.

Desde el entorno, envíe un mensaje de prueba controlado a una dirección que pueda comprobar y, a continuación, revise la bandeja de entrada y la carpeta de correo no deseado:

```bash
php -r 'mail("your-address@example.com", "Test message", "This is a test email.", "From: noreply@your-domain.com");'
```

En entornos Pro, inspeccione `/var/log/mail.log` en busca de errores de entrega, incluidos mensajes que indiquen explícitamente que se superó el máximo de créditos de SendGrid. Un envío correcto desde la aplicación no confirma por sí solo la entrega de la bandeja de entrada.

Si el problema persiste, envíe un ticket de asistencia con el entorno, la dirección de destinatario afectada, el asunto del mensaje y el tiempo de envío aproximado. El servicio de asistencia técnica puede revisar los registros de actividad de SendGrid de los últimos 30 días.

Ver [servicio de correo electrónico SendGrid](https://experienceleague.adobe.com/es/docs/commerce-on-cloud/user-guide/project/sendgrid) y [Configurar correos electrónicos salientes](https://experienceleague.adobe.com/es/docs/commerce-on-cloud/user-guide/project/outgoing-emails).

#### ¿Puedo obtener registros de correo electrónico de los últimos 30 días?

Sí. Envíe un ticket de asistencia técnica con el entorno y el intervalo de fechas. El Soporte técnico de Adobe extrae los registros de correo y los comparte con usted.

#### ¿Pueden restablecerse o aumentarse mis créditos de SendGrid?

**Integración y ensayo**

El umbral mensual publicado es de 12 000 correos electrónicos para las ramas Integración y Ensayo. Los créditos se renuevan automáticamente el primer día de cada mes. Los créditos de ensayo no se pueden aumentar.

**Producción**

La producción no tiene un límite mensual estricto, mientras que la reputación del remitente permanece en el 95 % o superior. La asignación diaria predeterminada es de 12 000 correos electrónicos y puede aumentar según el volumen de envío reciente. Si los mensajes de correo electrónico de producción se rechazan porque se superaron los créditos, envíe un vale de soporte técnico con el error de `/var/log/mail.log` y solicite un aumento. La aprobación depende de la reputación del remitente y de la causa de la cobertura del crédito.

**Tamaño del mensaje:** mensajes están limitados a 30 MB en total. Mantener los archivos adjuntos por debajo de 10 MB.

Ver [Correos electrónicos no enviados cuando se superaron los créditos de SendGrid](https://experienceleague.adobe.com/es/docs/experience-cloud-kcs/kbarticles/ka-25701), [limitación de archivos de SendGrid](https://experienceleague.adobe.com/es/docs/commerce-knowledge-base/kb/troubleshooting/miscellaneous/sendgrid-file-limitation) y [Correos electrónicos que se van a enviar a correo no deseado](https://experienceleague.adobe.com/es/docs/experience-cloud-kcs/kbarticles/ka-27596).

### &#x200B;10. Credenciales e implementaciones

#### ¿Cómo roto una contraseña de base de datos o un token de API de Fastly?

**Rotación planificada**

Solicite el cambio con al menos 48 horas de anticipación y proporcione una hora preferida en UTC. En el momento acordado, su equipo prepara el entorno para el mantenimiento y confirma la preparación del caso. Una vez que Adobe haya girado las credenciales, complete la implementación necesaria y las actualizaciones de configuración de Administración de Fastly.

**Compromiso sospechoso**

Notifique al Soporte de Adobe inmediatamente y marque el caso como urgente. Adobe rotará las credenciales lo antes posible sin el aviso de 48 horas planificado.

#### Mi implementación está bloqueada o el sitio está en modo de mantenimiento. ¿Qué debo hacer?

Una implementación que aún se está ejecutando puede bloquear una nueva implementación y es posible que vea &quot;Esperando a que se completen otras actividades&quot;. Compruebe el registro de implementación y la actividad actual en Cloud Console. Si la actividad no se puede cancelar a través de Cloud Console, envíe un ticket de asistencia con el ID de actividad y los detalles de error relevantes. Si la implementación permanece atascada o el entorno informa de un mantenimiento planificado, póngase en contacto con el servicio de asistencia para obtener ayuda. Varios problemas pueden provocar que una implementación se detenga, por lo que debe utilizar el registro de implementación y los detalles de la actividad para guiar el diagnóstico en lugar de asumir un módulo o estado de mantenimiento específico.

#### ¿Cómo deshabilito los trabajos de cron?

Ejecute lo siguiente antes de realizar trabajos de mantenimiento, como la reindexación:

```bash
vendor/bin/ece-tools cron:disable
```

Cuando haya terminado, ejecute:

```bash
vendor/bin/ece-tools cron:enable
```

Ver [propiedad Crons](https://experienceleague.adobe.com/es/docs/commerce-on-cloud/user-guide/configure/app/properties/crons-property).

### &#x200B;11. Obteniendo asistencia

#### ¿Cómo reabro un caso cerrado?

En un plazo de 14 días a partir de la clausura, contestar sobre el caso.

#### ¿Cuándo se puede cerrar un caso?

El soporte técnico puede cerrar un caso después de varios intentos de seguimiento si no responde antes de la fecha límite comunicada. El momento depende del contexto del caso y de los pasos siguientes acordados con usted. Esto es independiente del proceso de cierre automático de casos; la cronología depende del proceso de caso aplicable, por lo que no debe suponer un temporizador de cierre universal de tres días hábiles.

#### ¿Cómo recibo notificaciones sobre mantenimiento planificado?

Suscríbete a notificaciones dinámicas en [status.adobe.com](https://status.adobe.com/es-es/help/proactivesubscriptions) y selecciona Adobe Commerce.
