---
title: Instalar el atajo BotonPanico
permalink: /atajo/
---

# Atajo «BotonPanico»: envío automático

iOS no permite que una app envíe SMS por su cuenta. Con este atajo, el botón **SOS** de la app envía el mensaje con tu ubicación a cada contacto **sin que tengas que pulsar «Enviar»**, y luego llama a tu contacto 1.

## Instalar (recomendado)

**El enlace para instalarlo con un toque estará disponible aquí muy pronto.** Mientras tanto, créalo a mano con los pasos de abajo: toma unos 3 minutos.

Después de instalarlo:

1. En la app **Botón de Pánico SOS**, ve a **Configuración → Envío automático** y activa **«Enviar automáticamente con el atajo»**.
2. Pulsa **«Probar envío automático»**. La primera vez, iOS pregunta si el atajo puede enviar mensajes y llamar: elige **«Permitir siempre»**.
3. Opcional: **Ajustes → Accesibilidad → Tocar → Tocar atrás → Tocar tres veces → BotonPanico**, para activarlo con tres toques en la parte trasera del iPhone.

## Crearlo a mano

En la app **Atajos**, pulsa **+**, ponle de nombre exactamente **BotonPanico** y agrega estas acciones en orden:

1. **Preparar mensaje de alerta** (de Botón de Pánico).
2. **Obtener contactos de emergencia** (de Botón de Pánico).
3. **Repetir con cada** elemento de *Contactos de emergencia*. Dentro de la repetición:
   - **Enviar mensaje**: en el mensaje elige *Mensaje de alerta* (paso 1) y como destinatario el **Teléfono** del *Elemento de repetición*.
   - Toca la flecha de la acción y **desactiva «Mostrar al ejecutar»**.
4. **Obtener número para llamar** (de Botón de Pánico).
5. **Si** *Número para llamar* **tiene algún valor** → **Llamar** a *Número para llamar*.

Envía un mensaje individual a cada contacto. En las pruebas, el número para llamar viene vacío, así que no se hace ninguna llamada.

## Qué esperar

- Los mensajes salen desde tu número, por SMS o iMessage según la configuración de tu iPhone.
- Si el atajo falla o no está instalado, la app abre el envío manual para que no te quedes sin avisar.
- En algunas versiones de iOS el sistema podría volver a pedir confirmación; pruébalo en tu equipo.
- **En una emergencia grave, llama al número de emergencias de tu país.** Esta app no reemplaza a Emergencia SOS de Apple.

[Soporte](../soporte/) · [Política de privacidad](../privacidad/)
