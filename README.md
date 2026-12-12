# Fish Audio gratuito: ¿cuántos minutos genera al mes, si 500 caracteres dan para algo y cuándo conviene pagar? (precios, límites y API sin coste)

Fish Audio tiene un plan gratuito permanente: **$0 al mes, sin tarjeta de crédito, 8.000 créditos mensuales** (la empresa lo presenta como "hasta 7 minutos" de voz), **500 caracteres por generación** y **3 espacios de voces públicas**. Con eso puedes escuchar el catálogo de voces y sacar audios cortos. No te da para un canal monetizado ni para un episodio de podcast. El motivo no es solo la duración: la FAQ del propio producto dice que el audio del plan gratis es para uso personal y no comercial.

Aquí van las cuentas de cuánto rinde realmente ese 8.000, las restricciones que casi nadie menciona antes de registrarse, el precio exacto de cada plan de pago con el ahorro anual, y una ruta gratuita por API que la mayoría de artículos sobre "Fish Audio gratis" ni toca.

## Qué plan encaja con cada caso

> **Solo quieres probar o hacer audios sueltos:** plan Free, $0 y sin tarjeta, para clips de menos de 35 segundos.
> **Trabajo comercial, guiones largos o voces privadas:** Plus, $15/mes en mensual o **$11/mes pagando al año ($132 al año)**.
> **Equipo de hasta 3 personas y producción continua:** Pro, $100/mes o **$75/mes al año ($900 al año)**.
> **Más de 1.600 minutos al mes y 10 asientos:** Max, $999/mes o **$749/mes al año ($8.988 al año)**.

👉 [Ver los planes y precios actuales de Fish Audio](https://fish.audio/plan?fpr=updths)

## Los cuatro planes de Fish Audio, uno al lado del otro

| Plan | Créditos y minutos al mes | Caracteres por generación | Voces y extras | Precio y facturación | Enlace |
| --- | --- | --- | --- | --- | --- |
| **Free** | 8.000 créditos · hasta 7 min (≈6,4 min reales) | 500 | 3 voces públicas, sin privadas ni profesionales | $0/mes, sin tarjeta | [Empezar gratis](https://fish.audio/plan?fpr=updths) |
| **Plus** | 250.000 créditos · hasta 200 min | 15.000 | Públicas ilimitadas + 10 privadas, 1 profesional, Voice Design, generación prioritaria | $15/mes · $11/mes en anual ($132/año) | [Ver el plan Plus](https://fish.audio/plan?fpr=updths) |
| **Pro** | 2.000.000 créditos · hasta 1.620 min | 30.000 | Voces ilimitadas, 5 profesionales, 3 asientos de equipo, 7 días de garantía de devolución | $100/mes · $75/mes en anual ($900/año) | [Ver el plan Pro](https://fish.audio/plan?fpr=updths) |
| **Max** | 25.000.000 créditos · hasta 20.000 min | 30.000 | 15 voces profesionales, 10 asientos de equipo | $999/mes · $749/mes en anual ($8.988/año) | [Ver el plan Max](https://fish.audio/plan?fpr=updths) |

La tarjeta del plan Free también incluye el texto "Enhanced voice cloning" (clonación de voz mejorada). Lo que no aparece en ninguna tarjeta es cuánto dura de verdad el 8.000, y ahí está la primera sorpresa.

## Cuánto es de verdad 8.000 créditos

La FAQ de precios de Fish Audio da la fórmula: **cada minuto de generación cuesta unos 1.250 créditos**, porque la voz se factura a **1 crédito por byte UTF-8 de texto** y un minuto de habla en inglés ronda los 1.250 bytes. Divide 8.000 entre 1.250 y salen **6,4 minutos**. La página anuncia "hasta 7 minutos", así que hay unos 36 segundos de diferencia entre el número redondeado del marketing y la aritmética oficial. Esa referencia está calculada sobre inglés; en español los acentos y la ñ ocupan más de un byte, de modo que el mismo número de palabras puede consumir algo más de crédito.

El límite de 500 caracteres por generación es el que más molesta en la práctica. Vienen a ser **75–90 palabras en inglés y menos de 35 segundos de narración**. Un guion de 5 minutos para YouTube hay que partirlo en **9–12 fragmentos** y generarlos por separado, y aun así el total mensual sigue topado por esos 6–7 minutos. Si vas a rehacer una frase porque una palabra se pronuncia mal, ese reintento consume crédito otra vez.

## Las restricciones que no aparecen en la portada

### Solo tres espacios de voz, y todos públicos

El plan Free permite **3 espacios de voz públicos y cero privados**. Si estás probando la clonación con la voz de un cliente o con una voz de marca que todavía no quieres publicar, en el plan gratis queda expuesta en la biblioteca comunitaria. Los espacios privados empiezan en Plus, con 10.

### Sin Voice Design ni generación prioritaria

Dos funciones del catálogo de pago no existen en Free: **Voice Design** (diseñar una voz desde una descripción) y la **generación prioritaria sobre los modelos más recientes**. En Free la velocidad es la estándar.

### Los créditos no se acumulan

La FAQ lo dice sin rodeos: las cuotas mensuales se reinician al principio de cada ciclo y **los minutos no usados no pasan al mes siguiente**. Si un mes generas 3 minutos y el siguiente necesitas 10, no tienes 13 disponibles: tienes 7.

### El uso comercial del plan gratis

Aquí hay un detalle que conviene mirar con lupa, porque las fuentes oficiales no dicen exactamente lo mismo. La tarjeta del plan Free en la página de precios lista "Commercial use" sin ninguna condición. La FAQ de la página de producto, en cambio, es explícita: *"Commercial use requires an eligible paid plan and the rights to the voice and content you use. Free-plan audio is for personal, non-commercial use."*

La versión de la FAQ es la más concreta y la que deberías tomar como referencia: **el audio del plan gratuito es para uso personal, no comercial**. Si vas a monetizar un vídeo, insertar la voz en un anuncio o vender un curso narrado, necesitas un plan de pago y, además, tener los derechos de la voz y del texto. Antes de publicar nada con fines comerciales, confirma la condición vigente con el equipo de Fish Audio, porque la tarjeta del plan no la limita por escrito.

En los planes de pago el derecho tampoco es universal: se aplica a **voces verificadas que sean tuyas o para las que tengas autorización**. Clonar la voz de otra persona sin permiso no se arregla pagando.

👉 [Comparar el plan Plus, donde empiezan los derechos comerciales](https://fish.audio/plan?fpr=updths)

## La otra vía gratuita: la API

Si escribes código, hay dos modelos que se pueden usar sin pagar nada, y esto es lo que casi ningún artículo sobre el plan gratuito menciona.

- **`s2.1-pro-free`**: $0,00 por millón de bytes UTF-8. Se puede llamar con saldo previo cero y está sujeto al límite de **5 peticiones concurrentes** del nivel Starter.
- **`s3-pro-free`**: documentado por Fish Audio el 3 de diciembre de 2026. Es el mismo modelo que `s3-pro`, a $0, bajo límites de uso razonable. Se invoca en los mismos endpoints enviando `model: s3-pro-free`. No incluye las garantías que sí ofrece `s3-pro` bajo contrato enterprise (TTFA, DPA y retención cero de datos), así que sirve para pruebas, prototipos y desarrollo, no para producción con compromisos de cumplimiento.

Para comparar, la API de pago va a **$15,00 por millón de bytes UTF-8** en los modelos TTS principales, lo que equivale a unas 12 horas de habla en inglés, y `drama-3` lista a $50,00 (con promoción de lanzamiento a $10,00 en noviembre de 2026).

La API se factura aparte de la suscripción, con crédito prepago y sin necesidad de suscribirse. **Si solo vas a usar la interfaz web, esta ruta no te sirve**: no hay manera de aprovechar los modelos gratuitos sin escribir llamadas a los endpoints.

## Cuándo pasar a un plan de pago (y cuándo no)

La regla es más simple de lo que parece si miras qué te bloquea exactamente.

**Quédate en Free** si haces pruebas de voces, audios de menos de 35 segundos para uso personal, o quieres comprobar si el castellano del catálogo suena como esperas antes de comprometer dinero.

**Pasa a Plus** cuando aparezca cualquiera de estas tres cosas: necesitas publicar con fines comerciales, quieres generar más de 500 caracteres de una vez (15.000 en Plus), o necesitas mantener una voz privada. Con 250.000 créditos, unos 200 minutos, cubre a un creador individual que produce unas pocas horas de narración al mes.

**Pasa a Pro** si sois tres personas trabajando en la misma cuenta, si necesitas 30.000 caracteres por generación para no trocear guiones, o si quieres 5 espacios de voz profesionales. Es también el único plan cuya tarjeta anuncia **7 días de garantía de devolución**, un detalle que no aparece en Free, Plus ni Max.

**Max solo tiene sentido** por encima de 1.620 minutos al mes o con un equipo de hasta 10 personas. A $8.988 al año, un creador individual no lo amortiza.

Una referencia de mercado: el plan gratuito de ElevenLabs da 10.000 créditos al mes compartidos entre todos sus productos. Son cifras parecidas, pero se miden de forma distinta, así que compara minutos generados, no créditos.

## El ahorro real del pago anual y dos cosas que conviene comprobar

Los descuentos por pago anual son considerables y están publicados con el importe exacto:

- **Plus**: $15/mes en mensual son $180 al año. En anual, $132. Ahorras **$48**.
- **Pro**: $100/mes son $1.200 al año. En anual, $900. Ahorras **$300**.
- **Max**: $999/mes son $11.988 al año. En anual, $8.988. Ahorras **$3.000**.

La página lo resume como "3 months off when billed yearly" y la FAQ afirma que el pago anual ahorra **al menos un 25%** frente al mensual. Puedes cambiar entre mensual y anual cuando quieras; el cambio se aplica en el siguiente ciclo de facturación.

Dos cosas que la página no aclara y que no deberías dar por hechas. Primera: **no hay ningún campo que indique si el precio anual es una promoción de primer periodo o se mantiene en la renovación**. Los importes de $132, $900 y $8.988 son los que figuran hoy; no hay base para afirmar que suban ni que se queden igual. Segunda: **la garantía de devolución de 7 días solo está escrita en la tarjeta de Pro**. Si la devolución es un factor decisivo para ti, pregúntalo antes de contratar Plus.

Existe además una modalidad enterprise con precio a medida, que no aparece en la página de precios y hay que consultar aparte.

👉 [Ver el plan Pro con los 3 asientos y la garantía de 7 días](https://fish.audio/plan?fpr=updths)

## Preguntas frecuentes

**¿El plan gratuito es gratis para siempre?**
Sí. Es un nivel permanente, sin límite de tiempo y sin tarjeta. Lo que tiene tope son los 8.000 créditos mensuales y las funciones disponibles.

**¿Necesito tarjeta de crédito para empezar?**
No. El registro se hace con la cuenta y ya está.

**¿Puedo usar el audio gratuito en un YouTube monetizado?**
Por la FAQ del producto, no. El audio del plan Free es para uso personal y no comercial. Para monetizar necesitas un plan de pago y tener los derechos de la voz y del contenido.

**¿Los créditos que no gasto se acumulan para el mes siguiente?**
No. Se reinician cada ciclo y lo no usado se pierde.

**¿Hay alguna forma de usar Fish Audio gratis sin pasar por la web?**
Sí, con los modelos `s2.1-pro-free` y `s3-pro-free` de la API, a $0 por millón de bytes UTF-8. Requiere saber programar y acepta límites de uso razonable; el segundo no incluye las garantías enterprise de su versión de pago.

## Cómo lo resolvería según tu caso

Si tu plan es escuchar voces y montar clips cortos para uso personal, empieza en Free y no pagues nada hasta que te choque el límite de 500 caracteres o necesites privacidad. Si el audio va a generar ingresos, la decisión es Plus en anual: $132 al año es la entrada más barata a los derechos comerciales y a los 15.000 caracteres por generación.

Si sois un equipo de tres con producción continua, Pro a $900 al año sale más barato que tres Plus y añade los 30.000 caracteres, los 5 espacios profesionales y la garantía de 7 días. Max solo si de verdad pasas de 1.620 minutos mensuales.

Antes de pagar, confirma dos cosas: que tu uso entra en la categoría comercial según la FAQ vigente, y si necesitas un espacio de voz privado desde el primer día, porque en Free no existe.

👉 [Abrir la página de precios de Fish Audio y elegir plan](https://fish.audio/plan?fpr=updths)
