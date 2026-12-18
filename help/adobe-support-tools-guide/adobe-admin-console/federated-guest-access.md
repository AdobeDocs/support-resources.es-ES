---
title: Acceso de invitado federado
description: Obtenga información acerca del acceso de invitado federado en Adobe Admin Console. Incorpore socios externos como usuarios federados con los mismos controles de seguridad y SSO que los empleados.
feature-set: Experience Cloud Services
solution: Admin Console
feature: Admin Console
autotag-review: '2026-12-11T10:23:02.129Z'
TQID: 'https://experienceleague.adobe.com/IXPVSfoTTk-cBljyMDP0bkMvr9xWejDa7Id-Ixd92Lc'
product_v2:
  - id: d0a3eab4-7b10-4d96-a71e-6c0f8e7b7c87
    internal-label: CX Enterprise
feature_v2:
  - id: dab36b01-8bfa-48f3-8392-626455a058e6
    internal-label: Experience Cloud services
subfeature_v2:
  - id: d27b1945-f442-4607-91bd-537a0b16e687
    internal-label: Assets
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
source-git-commit: bd060635b1d1a3614baaac3b34f3aac019048872
workflow-type: tm+mt
source-wordcount: '1995'
ht-degree: 1%
---

# Acceso de invitado federado

El acceso federado de invitados permite a los administradores empresariales incorporar trabajadores de agencias, proveedores y consultores externos en Adobe Admin Console con el mismo SSO y los mismos estándares de seguridad que se aplican a los empleados internos.

>[ !IImportante]
>
>El acceso de invitado federado solo está disponible para organizaciones que compraron un plan empresarial directamente desde Adobe y que tienen al menos un directorio federado activo. Si la organización cumple estos criterios pero falta la característica en Admin Console, póngase en contacto con el [soporte técnico de Adobe](https://adminconsole.adobe.com/support).

## Información general

Anteriormente, la creación de un usuario de Federated ID requería la propiedad del dominio de correo electrónico. Ese requisito bloqueaba la incorporación de usuarios en dominios externos, incluidos los dominios de correo electrónico personal que no se pueden reclamar y los dominios reclamados por otras organizaciones.

Con el acceso de invitado federado, los administradores pueden agregar un usuario con cualquier dirección de correo electrónico como usuario federado de la organización. A continuación, el SSO se aplica de la misma manera para los empleados internos y los socios externos. La función admite un conjunto limitado de productos. Consulte [Productos compatibles](#supported-products).

## Productos compatibles

A los invitados federados solo se les pueden asignar los siguientes productos:

- AEM Assets as a Cloud Service
- AEM Sites
- Adobe Express
- GenStudio
- Workfront

No se puede asignar ningún otro producto a un invitado federado [sin consumir una licencia](https://helpx.adobe.com/es/business/enterprise/products-entitlements/manage-products/assign-products.html). Para proporcionar otros productos a los socios externos, use un [método de incorporación alternativo](https://helpx.adobe.com/es/business/enterprise/users/users-and-groups/manage-users-individually.html) que proporcione el derecho de licencia adecuado.

## Ventajas del acceso de invitado federado

El acceso federado para invitados ofrece las siguientes ventajas:

- **Colaboración perfecta.** Los socios externos tienen acceso a las herramientas de Adobe sin fricción.
- **Seguridad unificada.** Los administradores aplican políticas de autenticación y SSO coherentes para todos los usuarios.
- **Eficiencia operativa.** Ya no son necesarias soluciones para incorporar proveedores.
- **Acceso controlado.** Las cuentas de invitado federadas permanecen aisladas de las cuentas internas, por lo que los derechos y los activos permanecen separados.

## Casos de uso y escenarios empresariales

El acceso federado de invitados se adapta a las organizaciones que dependen de la experiencia externa, como los equipos de marketing que trabajan con agencias, los departamentos de TI que contratan consultores y las empresas que colaboran entre organizaciones.

Piense en un contratista de vendor.com que se una a una compañía para un proyecto corto. Anteriormente, la empresa solo podía incorporarse al contratista a través de una cuenta federada existente controlada por el empleador del contratista. Con acceso de invitado federado, la compañía agrega al contratista como invitado federado en su propio directorio. El contratista inicia sesión a través del SSO de la compañía para utilizar aplicaciones como Workfront o AEM Assets, sin necesidad de una dirección de correo electrónico en el dominio de la compañía.

La cuenta de invitado es independiente de la cuenta del empleador, con derechos y activos separados. El contratista puede cambiar entre las dos cuentas con el conmutador de cuentas. Cada conmutador requiere cerrar la sesión y volver a autenticarse con el método de inicio de sesión de la otra cuenta. Ninguna organización puede ver las cuentas de la otra, y el empleador no necesita hacer cambios.

## Cuentas de invitado federadas

Un invitado federado es una variación del tipo de cuenta de Federated ID que admite dominios de correo electrónico que la empresa no posee ni reclama. Los administradores pueden incorporar socios externos a un directorio federado y autenticarlos a través del proveedor de identidad de la organización (IdP).

Cada cuenta de invitado federada está vinculada a la organización que la creó, con sus propios derechos, recursos y federación. Permanece separado de cualquier otra cuenta que utilice la misma dirección de correo electrónico en otra organización.

## Administración de dominios

Los administradores agregan dominios externos en la ficha **[!UICONTROL dominios de invitado]** de [Admin Console](https://adminconsole.adobe.com/). Los dominios invitados no requieren prueba de propiedad y se pueden agregar dominios reclamables y no reclamables. Los propietarios de los dominios reclamados controlan si otras organizaciones pueden utilizar sus dominios como dominios invitados.

De forma predeterminada, todos los dominios reivindicados permiten el uso de dominios invitados. Cuando el propietario de un dominio bloquea el uso, otras organizaciones no pueden agregar el dominio como dominio invitado ni crear nuevos invitados federados con él. Los invitados federados existentes en ese dominio no pueden iniciar sesión hasta que el propietario permita el uso de nuevo.

### Añadir dominios invitados

Agregue un dominio invitado a un directorio federado para que los usuarios de ese dominio puedan incorporarse como invitados federados.

1. Inicia sesión en [Admin Console](https://adminconsole.adobe.com/) y ve a **[!UICONTROL Configuración]**.
1. En la lista **[!UICONTROL Directorios]**, abra el directorio al que desee agregar los dominios invitados.
1. Abra la ficha **[!UICONTROL Dominios de invitado]** y agregue los dominios.

### Revisar el uso de dominios invitados

Los propietarios de dominio pueden ver qué organizaciones utilizan sus dominios reclamados como dominios invitados. El uso del dominio invitado no afecta a la propiedad del dominio ni a los usuarios del propietario.

Para ver qué organizaciones utilizan los dominios reclamados como dominios invitados:

1. Inicia sesión en [Admin Console](https://adminconsole.adobe.com/) y ve a **[!UICONTROL Configuración]** > **[!UICONTROL Configuración de identidad]**.
1. Abra la ficha **[!UICONTROL Dominios]**.
1. Select **[!UICONTROL Más opciones (...)]** y, a continuación, seleccione **[!UICONTROL Descargar informe de acceso de invitado federado]**.

### Bloquear o permitir el uso de dominios invitados

Para bloquear o permitir que todas las organizaciones usen un dominio reclamado como dominio invitado, comuníquese con [Soporte técnico de Adobe](https://adminconsole.adobe.com/support). Adobe aplica el cambio por dominio.

Después de un bloque, ninguna organización puede agregar el dominio como dominio invitado. Las organizaciones que ya agregaron el dominio pierden acceso a él y los invitados federados existentes de ese dominio no pueden iniciar sesión.

## Seguridad y salvaguardias

El IdP sigue siendo la fuente de la verdad. Los socios externos ya deben tener una cuenta en el IdP de organización para poder incorporarse como invitados federados, lo que refleja cómo se incorporan los empleados como usuarios de Federated ID.

Antes del primer inicio de sesión, cada invitado federado completa una verificación única. Adobe envía un código de verificación a la dirección de correo electrónico del invitado y los comentarios y consentimientos de los invitados para unirse a la organización invitante. A los invitados que no hayan completado el flujo se les pedirá que lo hagan en el primer inicio de sesión.

## Experiencia del administrador

Incorporación de espejos de invitados federados Incorporación de usuarios federados normales:

- **Configurar dominios:** Los administradores [configuran dominios invitados](https://helpx.adobe.com/es/business/enterprise/directories-domains-access/directories-and-domains/add-domains-to-directories.html) en Admin Console.
- **Agregar usuarios:** Los invitados federados se agregan de la misma manera que los usuarios federados normales.
- **Asignar productos:** Los productos se [asignan](https://helpx.adobe.com/es/business/enterprise/products-entitlements/manage-products/assign-products.html) de la misma manera, pero solo se pueden asignar [productos compatibles](#supported-products). Los productos no compatibles, como Photoshop, fallan sin consumir licencias.
- **Enviar invitaciones de colaboración:** Los correos electrónicos de invitación incluyen el nombre de la organización propietaria del recurso o la instancia, lo que reduce la confusión cuando los usuarios cambian de perfil o cuenta.

Para facilitar la experiencia de inicio de sesión del invitado federado, considere la posibilidad de proporcionar vínculos de inicio de sesión específicos de directorios. Puede encontrar los vínculos de inicio de sesión en Admin Console:

1. Inicia sesión en [Admin Console](https://adminconsole.adobe.com/) y ve a **[!UICONTROL Configuración]** > **[!UICONTROL Configuración de identidad]**.
1. Abra la ficha **[!UICONTROL Dominios de invitado]**.
1. Copie el vínculo de inicio de sesión para compartirlo con los invitados federados.

Cualquier usuario del directorio puede utilizar estos vínculos de inicio de sesión, independientemente de si es o no un invitado federado.

## Experiencia del usuario final

Al iniciar sesión por primera vez, los invitados federados verifican su dirección de correo electrónico y consienten en unirse a la organización que los invita. Después, inician sesión a través del IdP de la empresa que realiza la invitación, como los empleados, incluso mediante el inicio de sesión iniciado por el IdP.

La introducción de una dirección de correo electrónico en la página de inicio de sesión estándar de Adobe no abre una cuenta de invitado federada. En su lugar, utilice [inicio de sesión iniciado por IdP](https://helpx.adobe.com/es/business/enterprise/identity-sso/set-up-identity/idp-initiated-sso-login.html) o un vínculo de inicio de sesión del administrador.

Cuando una dirección de correo electrónico está vinculada a varias cuentas de Adobe, el conmutador de cuentas las enumera todas después de iniciar sesión. A diferencia del cambio de perfil, el cambio de cuentas requiere volver a autenticarse porque cada cuenta tiene su propia federación o método de autenticación.

## Jerarquía de Global Admin Console

Solo las organizaciones con el acceso de invitado federado habilitado pueden agregar dominios de invitado. Un dominio invitado agregado por una organización principal es visible para todas las organizaciones secundarias de la jerarquía. La organización propietaria puede establecer relaciones de confianza con otras organizaciones de la jerarquía para utilizar el dominio como cualquier otro dominio reclamado.

Solo un directorio de la jerarquía puede agregar un dominio invitado determinado. Las organizaciones fuera de la jerarquía no pueden ver ni utilizar estos dominios invitados, ni siquiera con relaciones de confianza, y sus usuarios se agregan como ID empresariales administrados por Adobe o el propietario del dominio. Cuando se registra la misma dirección de correo electrónico en varias organizaciones, se crean cuentas de invitado federadas independientes, por lo que los usuarios deben cambiar entre cuentas.

## Preguntas frecuentes

**¿Por qué no veo la ficha Dominios de invitado?**

Si no ve la ficha **[!UICONTROL Dominios de invitado]**, es posible que su organización no reúna los requisitos para el acceso de invitado federado. Para ser elegible, debe tener un plan empresarial adquirido directamente de Adobe y al menos un directorio federado activo. Si cumple estos criterios pero aún no ve la ficha, póngase en contacto con el [Soporte técnico de Adobe](https://adminconsole.adobe.com/support) para solicitar la habilitación.

**Puedo ver la ficha Dominios de invitado, pero no puedo agregar el dominio que deseo. ¿Ocurre algún problema?**

El dominio externo que intenta agregar puede fallar durante el proceso de adición del dominio invitado debido a varias razones, entre ellas:

* El propietario del dominio bloqueó el acceso de invitado a ese dominio.
* El dominio ya se ha agregado como dominio invitado en un directorio de su organización.
* El dominio ya fue agregado como dominio invitado por otra organización de su jerarquía de Global Admin Console.
* El dominio no es válido o está incompleto.

**¿Qué sucede si ya he agregado socios externos a mi organización?**

Si ya ha incorporado socios externos a su organización, actualice esas cuentas en lugar de crear nuevas cuentas de invitado federadas. Esto evita la pérdida de recursos o datos.

Si ha añadido socios externos utilizando sus direcciones de correo electrónico originales, debe actualizar sus cuentas de autenticación. Consulte [Cambiar el tipo de identidad del usuario](https://helpx.adobe.com/es/business/enterprise/manage-users/switch-user-identity.html).

Si ha añadido socios externos como Federated ID en una dirección de correo electrónico diferente al dominio que ha reclamado, debe actualizar sus direcciones de correo electrónico. Para obtener más información, consulte [Editar detalles del usuario](https://helpx.adobe.com/es/business/enterprise/manage-users/user-management-strategies/bulk-upload-users.html).

**¿Por qué falla la asignación de productos para mis invitados federados?**

Solo se pueden asignar [productos compatibles](#supported-products) a invitados federados. Cualquier otra asignación de producto genera un estado de aprovisionamiento de **[!UICONTROL sin acceso]** para invitados federados.

Para revisar el estado de aprovisionamiento completo de los usuarios, descargue el informe de estado de la licencia:

1. Inicia sesión en [Adobe Admin Console](https://adminconsole.adobe.com/) y ve a **[!UICONTROL Usuarios]**.
1. Select **[!UICONTROL Más opciones (...)]** y, a continuación, seleccione **[!UICONTROL Informe de estado de licencia]**.

**El propietario del dominio acaba de revocar el acceso a mi dominio de invitado. ¿Qué va a pasar?**

* Cuando el propietario del dominio bloquea el acceso al dominio invitado para el dominio reclamado, ya no podrá usar ese dominio invitado para el acceso invitado federado.
* No puede agregar nuevos invitados federados con ese dominio de invitado.
* Los invitados federados existentes con ese dominio de invitado se colocan en un estado de *invitado federado revocado*. En este estado, los invitados federados revocados no pueden iniciar sesión en sus cuentas. Cualquier derecho asignado previamente a ellos se coloca en un estado de aprovisionamiento de **[!UICONTROL sin acceso]**.
* Cuando el propietario del dominio restaura el acceso al dominio de invitado, los invitados federados revocados anteriormente se reactivan. Cada invitado federado puede iniciar sesión una vez más y el estado de aprovisionamiento de derechos se actualiza a **[!UICONTROL completado]**, lo que permite el uso continuo de los productos asignados.

**¿Puedo usar UMAPI para administrar invitados federados?**

Sí, todas las capacidades de administración de usuarios existentes se aplican a los invitados federados. Para ver si un usuario es un invitado federado, agregue `federatedGuestInfo=true` a su solicitud y opte por recibir este detalle adicional.

**Soy un invitado federado, pero no puedo iniciar sesión en mi cuenta de invitado federado.**

Antes de poder iniciar sesión en su cuenta de invitado federada, debe completar el flujo de verificación única.

No puede acceder a una cuenta de invitado federada introduciendo su correo electrónico directamente en las páginas de inicio de sesión estándar de Adobe. En su lugar, utilice uno de los siguientes métodos:

* A través del portal de IdP de la organización o de la intranet (si lo ha configurado el administrador)
* Uso de un vínculo de inicio de sesión proporcionado por el administrador
* Inicie sesión en una cuenta diferente (empresarial/personal) vinculada a su correo electrónico y, a continuación, utilice el conmutador de cuentas para iniciar sesión en su cuenta de invitado federada

**Soy propietario de dominio y no quiero que otros usen mi dominio reclamado como dominio invitado.**

Póngase en contacto con el [Soporte técnico de Adobe](https://adminconsole.adobe.com/support). Adobe actualiza la configuración en su nombre y el cambio se aplica por dominio.
