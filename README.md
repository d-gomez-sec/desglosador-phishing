# Desglosador de Phishing

**▶ Pruébala aquí:** https://d-gomez-sec.github.io/desglosador-phishing/

Pegas el texto de un mensaje sospechoso y te señala, una por una, las técnicas de manipulación que usa y por qué funcionan. Tiene un modo propio para SMS.

En vez de decir «esto es phishing» sin más, enseña dónde está el engaño dentro del texto, para que quien la use aprenda a verlo por sí mismo. Al final, quien decide si un fraude sale bien es la persona que lee el mensaje, y esa lectura se puede entrenar.

![Ejemplo de mensaje de phishing](docs/mensaje-phishing.png)

---

## Dos modos

Un selector arriba elige el tipo de mensaje. El análisis del texto es el mismo en los dos; el modo SMS añade tres partes que solo tienen sentido en ese canal.

| | Correo o mensaje directo | SMS |
|---|---|---|
| Análisis del texto | ✓ | ✓ |
| Análisis de enlaces | ✓ | ✓ |
| Careo marca ↔ enlace | ✓ | ✓ |
| Análisis del remitente | | ✓ |
| Contraste con el canal oficial | | ✓ |
| Señales propias del canal | | ✓ |
| Qué hacer ahora | | ✓ |

---

## Cómo funciona

Pegas el mensaje completo, tal cual, y obtienes tres cosas.

**El mensaje marcado.** El texto original con las frases problemáticas resaltadas, con un color por familia de técnica y su leyenda.

**Las técnicas explicadas.** Una tarjeta por cada familia detectada, ordenadas por gravedad, con el resorte psicológico que usa y los fragmentos que la activan:

| Familia | Qué busca |
|---|---|
| Petición de datos | Credenciales, datos bancarios, «inicia sesión aquí»: lo que el fraude quiere robar al final |
| Petición de un código | «Pásame el código que te llegó»: el robo de cuentas de WhatsApp |
| Miedo y amenaza | Cuenta suspendida, actividad sospechosa, multas |
| Urgencia | Plazos, «última oportunidad», prisa |
| Cebo emocional | Premios, reembolsos, peticiones de ayuda |
| Suplantación de un familiar | «Hola mamá, se me ha roto el móvil, este es mi nuevo número» |
| Autoridad prestada | Nombres de empresas u organismos de confianza |
| Saludo genérico | «Estimado cliente», típico de los envíos masivos |

**El resumen.** Junta las señales encontradas en una lectura de conjunto. No da una puntuación numérica, porque aparentaría una precisión que no tiene.

### El careo marca ↔ enlace

Es la señal más importante. Si el texto nombra una marca conocida pero ningún enlace del mensaje lleva a un dominio oficial de esa marca, lo marca como suplantación. Ni el análisis de cabeceras ni el de dominios lo detectan: solo aparece al cruzar lo que dice el texto con adónde llevan los enlaces.

El ejemplo que trae es un caso real: un mensaje que decía venir de Spotify y Google para un concurso de pódcast, con un enlace a un dominio que no tenía nada que ver con ninguna de las dos.

### Análisis de enlaces

Saca los enlaces del texto y señala lo que se ve sin visitarlos: acortadores, `http://` sin cifrar, una IP como destino, una marca usada como subdominio de otro dominio (`paypal.algo-raro.com`) y dominios con muchos guiones.

No sigue las redirecciones, porque el navegador no lo permite. Para eso remite a un expansor de enlaces y a un detector de homógrafos.

---

## El modo SMS

### Análisis del remitente

Clasifica el número o el nombre por su forma, no por su dueño: no consulta ninguna base de datos ni envía el número a ningún servicio.

- **Móvil personal español.** Ningún organismo escribe desde uno, y una SIM de prepago cuesta unos euros y se tira en días.
- **Número extranjero.** Un organismo español no escribe desde otro país.
- **Número corto de servicio.** Cuesta más conseguirlo, pero también se alquila.
- **Nombre en vez de número.** Es el caso más importante. El nombre del remitente se puede falsificar, y si coincide con el de los mensajes legítimos, el móvil los mete en la misma conversación que los auténticos. Que ponga «AEAT» o el nombre de tu banco no prueba nada.

### Contraste con el canal oficial

Eliges quién dice ser el remitente y la herramienta te enseña qué hace y qué no hace nunca ese emisor, y cómo comprobarlo por un canal que abras tú. Hay trece perfiles, elegidos por lo frecuentes que son en España:

Agencia Tributaria · Correos y paquetería · bancos · Seguridad Social y SEPE · DGT · compañías de luz y gas · Apple, Google, Microsoft y Amazon · un familiar («Hola mamá, soy yo») · operadoras de telefonía · WhatsApp y el código de verificación · Bizum · compraventa de segunda mano · y uno genérico con las reglas que valen para todo lo demás.

Muchas veces esto resuelve el caso en segundos: la Agencia Tributaria nunca manda enlaces para cobrar una devolución, nadie necesita que aceptes una solicitud para enviarte dinero, y el código de verificación no se le pasa a nadie.

### Señales propias del canal

- **El acortador en un SMS.** Es casi obligatorio por el límite de caracteres, así que por sí solo no dice mucho. Pero esconde el destino justo donde la pantalla es pequeña y no hay vista previa.
- **La ruta inventada.** Algo como `bit.ly/AEAT-F451371` imita una referencia de expediente, pero en un acortador cualquiera puede escribir ahí lo que quiera.
- **El importe con céntimos.** Parece concreto y por eso resulta creíble, pero es el mismo para toda la campaña.
- **La brevedad.** Es cosa del canal y no dice nada de si el mensaje es legítimo.

### Qué hacer ahora

El modo SMS termina con los pasos concretos: no responder (responder confirma que el número está activo), comprobarlo por un canal propio, reenviarlo al **7726** (el número gratuito de las operadoras españolas para denunciar smishing), bloquear, avisar al INCIBE en el **017**, y qué hacer en las primeras horas si ya se pulsó el enlace y se metieron datos.

---

## Idioma

Funciona en español y reconoce también las señales más comunes en inglés, porque muchos fraudes llegan traducidos automáticamente o sin traducir.

---

## Uso

Abre `index.html` en cualquier navegador. Es un solo archivo, no hay que instalar nada y funciona sin conexión. El texto que analizas no sale de tu dispositivo.

Cada modo tiene un botón que carga un caso real de ejemplo, para ver cómo razona antes de probarla con tus mensajes. El del modo SMS es una campaña real que suplantaba a la Agencia Tributaria.

---

## Limitaciones conocidas

**Busca patrones conocidos; no entiende el mensaje.** Un fraude bien escrito, sin prisas ni errores, puede pasar sin activar ninguna señal. Que no salgan avisos no garantiza que el mensaje sea seguro, y la herramienta lo dice en pantalla, no solo aquí.

El catálogo de marcas y de patrones es limitado: si suplantan a una marca que no está, el careo no salta. Y como trabaja con coincidencias de texto, una redacción poco habitual se le puede escapar.

**El análisis del remitente no identifica a nadie.** Dice qué tipo de número es y qué implica, no de quién es. Saber el titular exige servicios de pago o dar el número a terceros, y eso es justo lo que la herramienta evita.

Los canales oficiales son de organismos y empresas de España.

---

## Lo que me llevo

- Una herramienta que solo da veredictos te acostumbra a depender de ella. Al diseñarla me propuse que, después de usarla unas cuantas veces, ya no hiciera falta: que quien la use reconozca los patrones solo.
- Las comprobaciones técnicas no ven el engaño que está en el texto. En un caso real, el análisis del dominio daba riesgo cero, y era correcto, porque el dominio no imitaba a nadie. El fraude estaba en que el mensaje decía venir de dos empresas que no tenían nada que ver con el enlace.
- Avisar de lo que la herramienta no puede ver forma parte de la herramienta. Si no lo dice, invita a confiar de más.
- Cada canal tiene sus propias reglas. El modo SMS salió de un caso real de smishing en el que no había cabeceras que leer y el remitente era un móvil cualquiera.
- Saber qué hace el emisor de verdad suele ser más rápido que analizar al falso. Saber que la Agencia Tributaria nunca manda enlaces de cobro resuelve el caso antes de mirar el mensaje con lupa, y por eso la tabla de canales oficiales acabó siendo lo más útil del modo SMS.
- Los fraudes sin enlaces obligaron a replantear el motor. La suplantación de un familiar y el robo del código de WhatsApp no traen enlaces ni marcas, y pasaban casi sin señales por un análisis pensado alrededor de las URL. Para detectarlos hicieron falta patrones de conversación.

---

## Licencia

MIT, ver [LICENSE](LICENSE).
