<picture><source media="(max-width: 600px)" srcset="arte/contesta-clientes-portada-cel.webp"><img src="arte/contesta-clientes-portada.webp" width="100%" alt="Contesta clientes, skill gratis de OPR. Un cliente pide dos piezas a 800 cada una y la respuesta sostiene el precio de 950 con buen modo."></picture>

<p align="center">
  <a href="#instálala-en-claude"><img src="arte/boton-descargar.webp" height="52" alt="Instalar en Claude"></a>
  <a href="#úsala-en-chatgpt"><img src="arte/boton-copiar.webp" height="52" alt="Usar en ChatGPT"></a>
</p>

<p align="center">Gratis. No necesitas cuenta de GitHub ni saber programar.</p>
<p align="center"><sub>Proyecto independiente de OPR Solutions. No está afiliado a Anthropic ni a OpenAI, ni respaldado por ellos.</sub></p>

**Pegas lo que te escribió un cliente y te propone qué contestar, con tu información, y te avisa qué dato falta en lugar de inventarlo.**

Una respuesta con un precio inventado o una promesa que no puedes cumplir cuesta más que tardarte en contestar. Y una mala reseña, contestada con coraje, se queda ahí para todos los que todavía no te conocen.

<picture><source media="(max-width: 600px)" srcset="arte/contesta-clientes-que-hace-cel.webp"><img src="arte/contesta-clientes-que-hace.webp" width="100%" alt="Llega un mensaje con una pregunta y una queja. La respuesta atiende las dos y deja marcado: confirma, ¿hay lugar para cuatro?"></picture>

## Instálala en Claude

<picture><source media="(max-width: 600px)" srcset="arte/contesta-clientes-instala-cel.webp"><img src="arte/contesta-clientes-instala.webp" width="100%" alt="Tres pasos: descarga el ZIP, prende Code execution and file creation y súbela en Plugins, Add, Upload plugin."></picture>

1. [Descarga el ZIP](https://github.com/Comunidad-OPR/contesta-clientes/releases/latest/download/contesta-clientes.zip) y no lo descomprimas.
2. Entra a [claude.ai](https://claude.ai) desde tu computadora. En **Settings > Capabilities**, prende **Code execution and file creation** (en algunas cuentas se llama **Create and edit files**).
3. Abre **Plugins > Add > Upload plugin** y sube el ZIP. Si tu menú dice **Customize**, entra a **Skills**, toca **+**, **Create skill** y **Upload a skill**.

Luego abre un chat, pega el mensaje y escribe:

```
Usa la skill contesta-clientes. Me escribieron esto, ¿qué contesto?
```

Mejora mucho si subes tu ficha de [conoce-tu-negocio](https://github.com/Comunidad-OPR/conoce-tu-negocio) y tu hoja de voz de [suena-a-ti](https://github.com/Comunidad-OPR/suena-a-ti).

## Úsala en ChatGPT

Ahí no se instala. [Descarga el ZIP](https://github.com/Comunidad-OPR/contesta-clientes/releases/latest/download/contesta-clientes.zip), súbelo a un chat nuevo y escribe:

```
Abre este ZIP, lee SKILL.md y sigue sus instrucciones. Me escribieron esto, ¿qué contesto?
```

La probamos así en el plan Go el 26 de diciembre de 2026 y funcionó.

## Qué te entrega

La respuesta lista para copiar y, aparte, lo que hay que confirmar antes de mandarla:

> En 800 no te lo puedo dejar, está en 950. Las dos piezas te salen en 1,900. ¿Te interesan?

**Antes de mandarla:** ¿sí haces algún precio por dos?

En una reseña mala le da la razón en lo que la tiene, dice qué cambiaste y sigue en privado. No nombra a tu empleado, no pone datos de la persona y no ofrece nada para que la borre, porque Google no lo permite.

En una queja tampoco promete reponer ni compensar si no se lo dijiste. Te lo sugiere aparte para que tú decidas.

## Cómo contesta

<picture><source media="(max-width: 600px)" srcset="arte/contesta-clientes-decide-cel.webp"><img src="arte/contesta-clientes-decide.webp" width="100%" alt="En un regateo sostiene tu precio, en una mala reseña da la razón en lo que la tiene, y con una alergia o una demanda te dice que llames tú."></picture>

Primero contesta lo que preguntaron y luego propone un solo siguiente paso. Lo que no viene en tu información lo deja marcado: `[confirma: ¿hay lugar el sábado?]`. Si el mensaje habla de una alergia, una lesión, una amenaza o una demanda, te dice que lo atiendas tú y por teléfono.

## Más formas de pedírsela

<details>
<summary><b>Una mala reseña</b></summary>

```
Usa contesta-clientes. Me dejaron esta reseña. Lo que pasó fue esto y ya cambiamos esto otro.
```
</details>

<details>
<summary><b>Un regateo</b></summary>

```
Usa contesta-clientes. Vale 950 y me ofrecen 800 por dos. No doy descuento.
```
</details>

<details>
<summary><b>Un audio larguísimo</b></summary>

```
Usa contesta-clientes. Esta es la transcripción del audio, sácame el pedido y qué le pregunto.
```
</details>

<details>
<summary><b>Preguntas que se repiten</b></summary>

```
Usa contesta-clientes. Con estos mensajes hazme las respuestas que más uso.
```
</details>

## Qué no hace

- **No manda nada.** Tú lees, ajustas y mandas.
- **No contesta sola las 24 horas.** Para eso es un bot, y antes de pagar uno conviene [probarlo](https://github.com/Comunidad-OPR/prueba-tu-agente).
- **No escribe reseñas falsas** ni presiona para que borren una.

No la hemos probado en una cuenta gratis de Claude. Usa lo que Claude dice que viene en ese plan.

## Sigue con estas

- [Conoce tu negocio](https://github.com/Comunidad-OPR/conoce-tu-negocio), para que conteste con tus precios y horarios.
- [Suena a ti](https://github.com/Comunidad-OPR/suena-a-ti), para que las respuestas suenen a ti.
- [El plugin Clientes](https://github.com/Comunidad-OPR/clientes), con 5 skills y 2 agentes en una sola descarga.

¿Quieres que GitHub te avise cuando la mejoremos? Con tu cuenta, arriba a la derecha toca **Watch > Custom > Releases**. Y si te sirvió, déjale una **estrella**.

---

<p align="center">Hecho por <a href="https://oprsolutions.mx">OPR Solutions</a> para su comunidad · <a href="https://instagram.com/soyoswaldoopr">@soyoswaldoopr</a><br>Tecnología clara para crecer.</p>
