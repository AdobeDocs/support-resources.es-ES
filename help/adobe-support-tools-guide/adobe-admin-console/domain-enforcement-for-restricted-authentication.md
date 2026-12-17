---
title: Aplicación de dominios para autenticación restringida
description: Obtenga información acerca de la aplicación de dominios en Adobe Admin Console. Restrinja los dominios de correo electrónico de la organización a su proveedor de identidad e impida la creación personal de Adobe ID.
feature-set: Experience Cloud Services
solution: Admin Console
feature: Admin Console
autotag-review: '2026-12-11T09:42:51.241Z'
TQID: 'https://experienceleague.adobe.com/KJXHYkAi-FAPea2M5Qdq-ketR53WBAnzT5--tbvzupE'
product_v2:
  - id: d0a3eab4-7b10-4d96-a71e-6c0f8e7b7c87
    internal-label: CX Enterprise
feature_v2:
  - id: dab36b01-8bfa-48f3-8392-626455a058e6
    internal-label: Experience Cloud services
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
topic_v2:
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
source-git-commit: 7a975ad758a9385977470ea96d2ff3079e94cc16
workflow-type: tm+mt
source-wordcount: '380'
ht-degree: 0%
---

# Aplicación de dominios para autenticación restringida

La aplicación de dominios limita las direcciones de correo electrónico de la organización al sistema de identidad que la organización administra en Adobe Admin Console. Con la aplicación del dominio, los administradores pueden impedir que los usuarios creen cuentas de Adobe ID personales con correos electrónicos de trabajo, lo que proporciona a la organización más control y visibilidad y reduce los riesgos de seguridad.

## Ventajas de restringir dominios

La aplicación del dominio ofrece varias ventajas:

- **Bloquear la creación de nuevas cuentas de Adobe ID:** Restringir las cuentas personales que usan correos electrónicos de la compañía.
- **Cree un flujo de trabajo de inicio de sesión coherente:** Envíe todos los inicios de sesión a través del proveedor de identidad de la organización.
- **Limitar cuentas de usuario y perfiles:** Quitar cuentas en la sombra y duplicadas.
- **Mejore la colaboración entre los usuarios finales:** Mantenga el uso compartido de recursos dentro del entorno administrado.
- **Bloquear la compra de software para uso personal:** Detener las compras no autorizadas realizadas con correos electrónicos de la empresa.

## Administrar aplicación de dominios

La aplicación de dominios está activada de forma predeterminada para los directorios Enterprise y Federated recién creados. Los administradores pueden utilizar la aplicación de dominios para lo siguiente:

- Restringir la creación de cuentas de Adobe ID en dominios propiedad de la organización.
- Mueva los usuarios de Adobe ID existentes a cuentas de Enterprise ID o Federated ID, que requieren el inicio de sesión seguro para el acceso a licencias y almacenamiento.
- Generar informes de los usuarios que tienen cuentas de Adobe ID en dominios forzados.
- Requiere que las cuentas de Adobe ID existentes cambien a una dirección de correo electrónico personal.

## Prácticas recomendadas de aplicación de dominios

Configure los dominios y directorios para que coincidan con los requisitos de autenticación y seguridad de la organización.

**Vincular dominios a directorios:** Para impedir que los usuarios de un dominio creen cuentas o usen el correo electrónico de la organización con fines personales, [vincule el dominio a un directorio que tenga habilitada la aplicación de dominios](https://helpx.adobe.com/es/business/enterprise/directories-domains-access/directories-and-domains/add-domains-to-directories.html).

**Transferir dominios a un directorio diferente:** Para permitir el uso personal del correo electrónico de la organización en uno o más dominios, [transfiera los dominios a un directorio de destino](https://helpx.adobe.com/es/business/enterprise/directories-domains-access/directories-and-domains/move-domains-across-directories.html) y, a continuación, desactive la aplicación de dominios para ese directorio.

**Permitir la creación automática de cuentas:** Para permitir que los usuarios creen un Federated ID con solo una dirección de correo electrónico, habilite la aplicación del dominio y la [creación automática de cuentas](https://helpx.adobe.com/es/business/enterprise/directories-domains-access/directories-and-domains/enable-automatic-account-creation.html).
