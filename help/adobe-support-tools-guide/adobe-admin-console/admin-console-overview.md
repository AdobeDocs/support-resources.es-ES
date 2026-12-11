---
title: Información general de Admin Console
description: Cómo los clientes de Adobe pueden utilizar Adobe Admin Console para administrar las licencias, los usuarios, el almacenamiento, los paquetes, la configuración y el acceso a la organización en toda la empresa.
feature-set: Experience Cloud Services
solution: Admin Console
feature: Admin Console
exl-id: 34be803e-da0f-4968-bb54-171be200a875
product_v2:
  - id: f7bdf6be-dd3b-4d2d-ac52-0e62ed0d3102
    internal-label: Admin Console
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
source-git-commit: a4ba265c36bd4ba6c7c563879834f2c59fdc58a4
workflow-type: tm+mt
source-wordcount: '2011'
ht-degree: 3%
---
# Información general de Adobe Admin Console

Se aplica a empresas y equipos.

Adobe Admin Console es una ubicación central para administrar las autorizaciones de Adobe en toda la organización. Puede utilizarlo para administrar sus licencias, usuarios y pagos. Vaya aquí para [iniciar sesión en Admin Console](https://adminconsole.adobe.com). Para obtener más información, vea el siguiente [vídeo](https://helpx.adobe.com/es/enterprise/using/admin-console.html).

Cada pestaña de Admin Console le permite realizar varias tareas. Select utiliza el nombre de la pestaña vinculada (la primera palabra de cada elemento) para ir a esa sección.

- [Información general](#overview): vea un resumen de las licencias adquiridas y las acciones rápidas para configurar su organización.
- [Productos](#products): asigne licencias a usuarios y grupos. Como cliente de Enterprise, puede administrar perfiles de producto.
- [Usuarios](#users): crea, actualiza y elimina cuentas de usuario que dan derecho a los usuarios finales a los productos y servicios de Adobe.
- [Paquetes](#packages): descargue paquetes preconfigurados o créelos para las aplicaciones de escritorio que planea implementar.
- [Cuenta](#account): Administre los contratos y acuerdos de su organización con Adobe.
- [Almacenamiento](#storage): administre carpetas de usuarios individuales y carpetas compartidas y vea la cuota de almacenamiento consumida por los usuarios.
- [Información](#insights): vea, cree y descargue informes de asignación de licencias y realice un seguimiento de los cambios realizados en Admin Console.
- [Configuración](#settings): reclamar dominios, limitar el acceso a las características de uso compartido, agregar notas para los usuarios finales y establecer niveles de protección de contraseña.

Si no puede iniciar sesión en Admin Console, consulte [Resolver problemas de inicio de sesión en la cuenta de Adobe](https://helpx.adobe.com/es/manage-account/kb/account-password-sign-help.html).

## [!UICONTROL Información general] {#overview}

La ficha **[!UICONTROL Información general]** muestra de manera eficaz una gran cantidad de información sobre las licencias de productos. Muestra el estado de las licencias del plan, es decir, el número de licencias asignadas del total de licencias disponibles. También hay algunos vínculos rápidos disponibles para agregar usuarios y administradores.

## Select para su organización

Un administrador puede pertenecer a varias organizaciones. Si una compañía tiene varias filiales que existen como organizaciones independientes, o si cada filial tiene un acuerdo de licencia independiente, se puede asignar el mismo administrador a todas las organizaciones.

Si es administrador de varias organizaciones, puede cambiar de una organización a otra con el selector de organizaciones. La organización seleccionada muestra una marca de verificación verde junto al nombre de la organización.

![Admin Console Select para su organización](assets/admin-console-select-your-org.png "Selector de organización")

Si la organización forma parte de un Global Admin Console, aparece un icono de jerarquía junto al nombre de la organización. También puede ver la ruta de la organización y determinar su ubicación dentro de la jerarquía. Por ejemplo, en la captura de pantalla, el administrador es miembro de una organización de nivel superior y las organizaciones secundarias tienen una ruta de Global Admin Console como Organización principal > Organización secundaria, donde la organización secundaria está anidada en la organización principal. En este contexto, cada organización de la ruta es una Adobe Admin Console; una organización secundaria es una Admin Console secundaria de la jerarquía.

![admin console selecciona tu organización secundaria](assets/admin-console-select-your-org-hierarchy.png "Ubicación de la organización en la jerarquía de un Global Admin Console")

Si tiene una estructura organizativa compleja con muchas Admin Consoles o si desea dividir su Admin Console principal en varias consolas, puede [adoptar Global Admin Console](https://experienceleague.adobe.com/es/docs/support-resources/adobe-support-tools-guide/adobe-admin-console/adopt-global-administration). Global Admin Console agrupa estas Admin Consoles de Adobe en una estructura jerárquica, como un organigrama, de modo que los administradores globales puedan administrar las consolas secundarias y asignarles productos mientras los administradores de sistemas continúan la administración diaria en cada consola. Por ejemplo, corporaciones multinacionales, consorcios educativos, distritos escolares grandes y agencias gubernamentales grandes.

## [!UICONTROL Productos] {#products}

Quién puede ver esta pestaña: Administradores del sistema, Administradores de productos y Administradores de perfiles de productos.

**Empresa**

La página **[!UICONTROL Productos]** de [Admin Console](https://adminconsole.adobe.com) proporciona opciones para administrar sus productos y perfiles de producto. Los perfiles de producto permiten habilitar todas las aplicaciones y servicios de Adobe disponibles en el plan o un subconjunto de ellos, así como personalizar la configuración asociada a un producto o plan determinado. A continuación, puede asignar administradores, denominados Administradores de productos, a los perfiles de producto. Estos administradores añaden usuarios finales a los perfiles de producto que administran.

Para obtener más información, consulte:

- [Administrar productos](https://helpx.adobe.com/es/enterprise/using/manage-products.html)
- [Administración de perfiles de producto](https://experienceleague.adobe.com/es/docs/support-resources/adobe-support-tools-guide/adobe-admin-console/manage-product-profiles)

**Equipos**

La página **[!UICONTROL Productos]** de [Admin Console](https://adminconsole.adobe.com) le permite asignar licencias de productos a los usuarios. Para asignar una licencia de producto a un usuario o grupo, seleccione el producto que desee en la página **[!UICONTROL Productos]** y haga clic en **[!UICONTROL Agregar usuario]**.

Introduzca el nombre o la dirección de correo electrónico del usuario. Puede buscar usuarios existentes o agregar un usuario especificando una dirección de correo electrónico válida y rellenando la información en pantalla. Haga clic en **[!UICONTROL Save]**. Se envía un correo electrónico al usuario o grupo que confirma el acceso a la aplicación.

Para obtener más información, consulte:

- [Asignar o cancelar la asignación de licencias](https://helpx.adobe.com/es/enterprise/using/assign-licenses-to-teams-users.html)
- [Agregar o quitar productos o licencias](https://helpx.adobe.com/es/enterprise/using/add-products-and-licenses.html)

## [!UICONTROL Usuarios] {#users}

La página **[!UICONTROL Usuarios]** de [Admin Console](https://adminconsole.adobe.com) le permite crear, buscar, actualizar y quitar cuentas de usuario. Estas cuentas de usuario dan derecho a los usuarios finales de su organización a los productos y servicios de Adobe. También puede utilizar flujos de trabajo de edición masiva para añadir usuarios o modificar los detalles del usuario y las asignaciones de licencias.

Para obtener más información, consulte:

- [Administrar usuarios](https://helpx.adobe.com/es/enterprise/using/users.html)
- [Administrar grupos de usuarios](https://helpx.adobe.com/es/enterprise/using/user-groups.html)

## [!UICONTROL Cuenta] {#account}

Quién puede ver esta pestaña: Administradores del sistema y Administradores de contratos.

Los administradores de sistemas y contratos pueden administrar los contratos de Adobe de su organización desde la ficha **[!UICONTROL Cuenta]** en Admin Console.

Según el plan (Enterprise, VIP, VIP Marketplace o Teams), puede:

- Ver detalles clave del contrato, como el ID del contrato, el estado, la fecha de vencimiento/aniversario, las aplicaciones y las licencias.
- Cambie el nombre para mostrar de los contratos para facilitar la identificación.
- Añadir o eliminar administradores de contratos.
- Administrar detalles de pago, facturas y renovaciones.
- Consulta los datos de contacto del administrador de cuentas de Adobe.

Más información: [Administrando tu cuenta](https://helpx.adobe.com/es/enterprise/using/accounts.html).

## [!UICONTROL Insights] {#insights}

Quién puede ver esta pestaña: Administradores del sistema.

### [!UICONTROL Registro de auditoría]

**[!UICONTROL Registro de auditoría]** le ayuda a asegurar el cumplimiento continuo, protegiéndose contra cualquier acceso inapropiado al sistema y auditando el comportamiento sospechoso dentro de su organización.

Como Administrador de sistemas, tiene visibilidad total de los cambios realizados en [Admin Console](https://adminconsole.adobe.com/). Puede buscar en el registro de auditoría en función del tipo de acciones, cuándo se produjeron y quién las realizó.

A continuación, vea y descargue estos informes para un análisis más detallado. Más información: [Use el registro de auditoría para hacer un seguimiento de asignaciones y eventos de usuarios](https://helpx.adobe.com/es/enterprise/using/audit-logs.html).

### [!UICONTROL Informes de asignación]

Con los informes de asignación de licencias, puede realizar un seguimiento de los datos de asignación de licencias de su organización y planificar las implementaciones de licencias de los usuarios. Los datos de asignación de licencias solo admiten licencias de usuario con nombre para productos de Creative Cloud y Document Cloud comprados bajo el Contrato de licencia de Enterprise Term.

Más información: [Informes de asignación de licencias para productos empresariales](https://helpx.adobe.com/es/enterprise/using/assignment-reports.html).

## [!UICONTROL Almacenamiento] {#storage}

Quién puede ver esta ficha: Administradores de sistema y administradores de almacenamiento (sólo para los clientes migrados al [modelo de almacenamiento agrupado](https://helpx.adobe.com/es/enterprise/using/manage-adobe-storage.html)).

La **[!UICONTROL página de almacenamiento]** en [Admin Console](https://adminconsole.adobe.com) le proporciona visibilidad del almacenamiento en todas sus aplicaciones de Creative Cloud. Las cuotas de almacenamiento son flexibles para los usuarios finales hasta la cantidad de almacenamiento adquirido por la organización.

También puede ver cuánta cuota utilizan los usuarios individuales y la cuota general que consumen todos los usuarios.

Más información: [Administrar almacenamiento de Adobe](https://helpx.adobe.com/es/enterprise/using/manage-adobe-storage.html).

## [!UICONTROL Paquetes] {#packages}

Quién puede ver esta pestaña: Administradores del sistema y administradores de implementación.

La página **[!UICONTROL Paquetes]** de [Admin Console](https://adminconsole.adobe.com) proporciona la siguiente funcionalidad. Utilícelas cuando planee implementar aplicaciones de escritorio para los usuarios finales de su organización.

- Descargar paquetes preconfigurados con [Plantillas de Adobe](https://helpx.adobe.com/es/enterprise/using/package-templates.html).
- Cree empaquetadores personalizados de [Licencias de usuario con nombre](https://helpx.adobe.com/es/enterprise/using/create-nul-packages.html) o [Licencias de dispositivos compartidos](https://helpx.adobe.com/es/enterprise/using/create-sdl-packages.html) (para instituciones educativas) con la configuración y las aplicaciones que desea que tengan los usuarios finales.
- Habilite las notificaciones por correo electrónico para recibir notificaciones cuando haya nuevas versiones de productos disponibles.
- Vea los paquetes anteriores que usted u otros administradores de su organización han creado. Además, puede ver los detalles de un paquete específico y realizar un seguimiento de las actualizaciones disponibles para las aplicaciones del paquete.
- Descargue herramientas de TI como [Administrador de actualizaciones remotas](https://helpx.adobe.com/es/enterprise/using/using-remote-update-manager.html) y [Herramienta de instalación de Adobe Update Server](https://helpx.adobe.com/es/enterprise/using/update-server-setup-tool.html).
- Descargue la herramienta de línea de comandos de Adobe Extension Manager para [instalar extensiones y complementos](https://helpx.adobe.com/es/enterprise/using/manage-extensions.html) desde el formato de contenedor de archivos ZXP.

Para obtener más información, consulte [Empaquetar aplicaciones a través de Admin Console](https://helpx.adobe.com/es/enterprise/using/package-apps-admin-console.html).

## [!UICONTROL Configuración] {#settings}

Quién puede ver esta ficha: Administradores de sistemas y administradores de almacenamiento.

Los administradores de almacenamiento solo pueden obtener acceso a [configuración de recursos](https://helpx.adobe.com/es/enterprise/using/asset-settings.html) y [registros de contenido](https://helpx.adobe.com/es/enterprise/using/content-logs.html). Los administradores del sistema pueden ver o modificar la configuración según su plan.

>[!NOTE]
>
> Adobe no proporciona una capacidad nativa para que los administradores de nivel superior comparen la configuración actual de Admin Console con los valores predeterminados seguros recomendados por Adobe. Los administradores pueden consultar las directrices de configuración recomendadas por Adobe y validar la conformidad mediante el proveedor de identidad de su organización, las herramientas de administración de puntos de conexión y los procesos de auditoría interna.

## Contactos de privacidad y seguridad

En caso de que se produzca un incidente de seguridad relacionado con nuestras soluciones de software, las notificaciones se envían a los responsables de cumplimiento correspondientes. Para garantizar la notificación rápida, como administrador del sistema debe especificar quiénes son los responsables de seguridad, protección de datos y cumplimiento normativo. Para obtener más información, consulte [Contactos de privacidad y seguridad](https://helpx.adobe.com/es/enterprise/using/security-contacts.html).

## [!UICONTROL Configuración de la consola]

Con [Configuración de la consola](https://helpx.adobe.com/es/enterprise/using/console-settings.html), puede agregar notas personalizadas para que los usuarios finales se comuniquen con ellos acerca de cómo obtener asistencia si encuentran problemas o requieren asistencia.

Elija un idioma de correo electrónico predeterminado para su organización, para recibir correos electrónicos sobre los estados de la cuenta, como cambios de suscripción o caducidad de la tarjeta de crédito. Si tienes una suscripción a equipos comprada directamente desde Adobe, puedes cambiar el nombre de tu equipo desde **[!UICONTROL Configuración de la consola]**.

## [!UICONTROL Registros de contenido]

Como administrador, puede descargar informes detallados sobre cómo los usuarios finales trabajan con los recursos corporativos, como carpetas, archivos y bibliotecas. Estos informes se denominan [registros de contenido](https://helpx.adobe.com/es/enterprise/using/content-logs.html).

## Aplicación de dominios

Los administradores del sistema pueden restringir los dominios que pertenecen a la organización para evitar que los usuarios creen y utilicen cuentas personales de Adobe ID. Esto limita el uso de datos personales, mejora la seguridad y permite el uso compartido de recursos únicamente entre los usuarios de la organización.

Más información: [Aplicación de dominio para la autenticación restringida](https://helpx.adobe.com/es/enterprise/using/restricting-domains.html).

## Identidad

[Los tipos de identidad](https://helpx.adobe.com/es/enterprise/using/identity.html) permiten que las organizaciones tengan diferentes niveles de control sobre las cuentas y los datos de los usuarios. Afecta a la forma en que su organización almacena y comparte recursos.

## [!UICONTROL Configuración de recursos]

[La configuración de recursos](https://helpx.adobe.com/es/enterprise/using/asset-settings.html) proporciona a una organización control sobre cómo sus empleados comparten sus recursos fuera de la organización. La configuración de recursos se utiliza junto con otros sistemas de aplicación de políticas de la organización (no proporcionados por Adobe) para garantizar que los recursos solo se compartan con personas y organizaciones externas adecuadas.

## Configuración de autenticación

[La configuración de autenticación](https://helpx.adobe.com/es/enterprise/using/authentication-settings.html) admite varios niveles y directivas de protección con contraseña para garantizar la seguridad. Puede especificar un nivel de protección de contraseña para aplicarlo a todos los usuarios de su organización.

## Configuración de cifrado

[Configuración de cifrado](https://helpx.adobe.com/es/enterprise/using/encryption.html) genera claves de cifrado dedicadas para capas adicionales de control y seguridad.

## Políticas de proyecto

Como Administrador del sistema, puede controlar quién tiene permiso para crear y administrar proyectos en su organización. De forma predeterminada, todos los usuarios agregados a Admin Console pueden crear y administrar proyectos.

Más información: [Políticas de proyecto](https://helpx.adobe.com/es/enterprise/using/projects-in-business-storage.html#project-policies).

## Asistencia

Para ponerse en contacto con el Servicio de atención al cliente de Adobe, vaya a la página de soporte técnico en [Admin Console](https://adminconsole.adobe.com/), que le permite hacer lo siguiente:

- Administrar los casos de asistencia (solo para empresas)
- Creación de casos (solo para empresas)
- Conecte con los representantes del Servicio de atención al cliente de Adobe
- Programar sesiones de expertos
- Examinar los temas de ayuda y foros más populares

Para obtener más información acerca de las opciones de soporte, consulte [Sesiones de expertos y de soporte](https://helpx.adobe.com/es/enterprise/using/support-and-expert-services.html).
