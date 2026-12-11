<p align="center">
  <img src="assets/banner.jpg" alt="BiciMunicipal: Alquiler de bicis eléctricas para ayuntamientos" width="100%">
</p>

<p align="center">
<picture><source media="(prefers-color-scheme: dark)" srcset="assets/ui-estado-oscuro.png"><img src="assets/ui-estado-claro.png" alt="Estado: Trabajo de la carrera" height="44"></picture>
&nbsp;
<a href="https://miguellcruzz.github.io/Escaparate-BiciMunicipal/assets/recorrido.mp4"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/ui-boton-video-oscuro.png"><img src="assets/ui-boton-video-claro.png" alt="Ver el vídeo" height="44"></picture></a>
&nbsp;
<a href="https://portfolio-miguellcruzz.vercel.app"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/ui-boton-portfolio-oscuro.png"><img src="assets/ui-boton-portfolio-claro.png" alt="Portfolio" height="44"></picture></a>
</p>

> [!IMPORTANT]
> **Esto es un escaparate.** El código de BiciMunicipal es privado. Aquí está todo lo demás: para qué sirve, cómo está hecho, cómo está organizado, con qué tecnologías, capturas y un vídeo. Si estás en un proceso de selección y quieres ver el código, [escríbeme](mailto:miguel.digitaltech.ai@gmail.com) y te doy acceso.

<p align="center">
  <img src="assets/mockup.jpg" alt="BiciMunicipal en el escritorio y en el móvil" width="100%">
</p>

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/ui-titulo-que-oscuro.png"><img src="assets/ui-titulo-que-claro.png" alt="Qué es" width="100%"></picture>

**BiciMunicipal** · Alquiler de bicis eléctricas para ayuntamientos. Una web para el ciudadano, otra para el ayuntamiento, dos backends y un simulador que mueve las bicis por calles reales.

<img src="assets/ui-ficha.png" alt="Mi papel: Backends, simulador y las dos webs. Cuándo: Septiembre – diciembre 2026. Contexto: Tecnologías y Sistemas Web · UCLM. Estado: Trabajo de la carrera." width="100%">

**El problema.** La asignatura pedía un sistema de alquiler de bicicletas eléctricas para ayuntamientos, con pagos, mapas y varios servicios que dependen unos de otros. El reto era que todo funcionara junto y aguantara cuando un servicio externo falla.

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/ui-titulo-para-oscuro.png"><img src="assets/ui-titulo-para-claro.png" alt="Para qué sirve" width="100%"></picture>

<img src="assets/ui-para-que.png" alt="El ayuntamiento: Carga su municipio, ubica las estaciones, compra bicicletas con Stripe, las reparte y sigue en directo las que están en marcha. El ciudadano: Se da de alta con un pago único, alquila una bici en la estación donde está y consulta su historial. El simulador: Mueve cada bici alquilada por una ruta real hasta otra estación y la devuelve sola al llegar." width="100%">

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/ui-titulo-video-oscuro.png"><img src="assets/ui-titulo-video-claro.png" alt="En vídeo" width="100%"></picture>

<p align="center">
  <a href="https://miguellcruzz.github.io/Escaparate-BiciMunicipal/assets/recorrido.mp4"><img src="assets/recorrido.gif" alt="Recorrido por BiciMunicipal" width="100%"></a>
  <br>
  <sub>Recorrido de medio minuto. <a href="https://miguellcruzz.github.io/Escaparate-BiciMunicipal/assets/recorrido.mp4">Ver el vídeo en alta calidad</a>.</sub>
</p>

> [!NOTE]
> Las capturas usan usuarios de prueba y coordenadas de prueba. No incluyo la pantalla del código QR del doble factor.

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/ui-titulo-hice-oscuro.png"><img src="assets/ui-titulo-hice-claro.png" alt="Qué hice" width="100%"></picture>

- **Cinco piezas que se hablan por API:** usuarios, y estaciones con sus alquileres, en Spring Boot con MySQL; un simulador; y dos webs en Angular, la del ciudadano y la del ayuntamiento.
- **El ciudadano ve en el mapa la estación más cercana** con sus bicis y su batería. Al alquilar, el simulador lleva la bici por rutas reales de CartoCiudad y la devuelve sola al llegar.
- **El panel del ayuntamiento sigue en directo las bicis en marcha** por WebSocket, y compra bicicletas nuevas con Stripe en modo de prueba.
- **Seguridad:** contraseñas con BCrypt, un token de sesión que los servicios validan entre sí y segundo factor con Google Authenticator.
- **Sin carreras:** si dos personas alquilan la misma bici a la vez, solo una lo consigue, y cada fallo de un servicio externo tiene su respuesta prevista.
- **Pruebas de extremo a extremo** con Cucumber y Playwright: un navegador real alquila una bici, comprueba que el simulador la mueve y la deja como estaba.

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/ui-titulo-arq-oscuro.png"><img src="assets/ui-titulo-arq-claro.png" alt="Arquitectura" width="100%"></picture>

```mermaid
flowchart LR
    C["Web del ciudadano<br/>Angular + Leaflet"] --> U["Servicio de usuarios<br/>Spring Boot + MySQL"]
    C --> E["Estaciones y alquileres<br/>Spring Boot + MySQL"]
    A["Web del ayuntamiento<br/>Angular"] --> E
    A --> U
    E <-->|valida el token| U
    E --> S["Simulador<br/>Spring Boot"]
    S --> CC["CartoCiudad<br/>rutas reales"]
    S -.->|WebSocket| A
    A --> ST["Stripe<br/>modo de prueba"]
```

- **Cada servicio tiene su base de datos** y se hablan por API. La sesión se comprueba entre servicios con un token.
- **El simulador mueve las bicis alquiladas** por rutas reales y avisa al panel del ayuntamiento por WebSocket.
- **Alquiler a prueba de choques:** dos personas no pueden llevarse la misma bici, aunque lo intenten a la vez.
- **Cada fallo externo tiene respuesta:** si CartoCiudad o Stripe no contestan, el sistema sabe qué hacer.

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/ui-titulo-org-oscuro.png"><img src="assets/ui-titulo-org-claro.png" alt="Cómo está organizado" width="100%"></picture>

```text
beusu/            servicio de usuarios, sesión, doble factor y pagos (Spring Boot)
bealquileres/     servicio de municipios, estaciones, bicicletas y alquileres (Spring Boot)
simulador/        simulador de la circulación por rutas reales (Spring Boot)
feayto/           web del ayuntamiento (Angular), con sus pruebas de extremo a extremo
feusu/            web del ciudadano (Angular), con sus pruebas de extremo a extremo
database/         creación de las bases de datos y migraciones
pruebas/jmeter/   prueba de rendimiento
docs/             decisiones de diseño

Cada servicio separa sus capas: http, services, dao, model y dto.
```

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/ui-titulo-tec-oscuro.png"><img src="assets/ui-titulo-tec-claro.png" alt="Tecnologías" width="100%"></picture>

<img src="assets/lenguajes.png" alt="Lenguajes del código: Java 48,8 %, TypeScript 25,8 %, CSS 16,8 %, HTML 6,8 %, Otros 1,8 %" width="100%">

<sub>Java en los tres servicios de Spring Boot; TypeScript, HTML y CSS en las dos webs de Angular.</sub>

<img src="assets/ui-tecnologias.png" alt="Con qué está hecho: Angular, Spring Boot, Java, MySQL, TypeScript, Leaflet, Stripe, Playwright. Servicios: Java 21 y Spring Boot (MVC, Data JPA, Validation, Mail y WebSocket), documentados con Swagger. Webs: Angular 18, TypeScript y RxJS, mapas con Leaflet, Stripe.js y QR para el doble factor. Datos: MySQL, una base por servicio; H2 en memoria para las pruebas. Servicios externos: CartoCiudad (rutas y municipios), IDEE (direcciones), OpenStreetMap, Stripe en modo de prueba y SMTP. Pruebas: JUnit 5, Mockito y MockMvc, Cucumber, Jasmine y Karma, Playwright para extremo a extremo y JMeter para rendimiento." width="100%">

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/ui-titulo-trabajo-oscuro.png"><img src="assets/ui-titulo-trabajo-claro.png" alt="Cómo se trabaja" width="100%"></picture>

- **Cada servicio se prueba solo:** base de datos en memoria y los demás servicios sustituidos por dobles.
- **Escenarios en lenguaje natural** con Cucumber, pruebas de extremo a extremo con un navegador real y una prueba de rendimiento con JMeter.
- **Las decisiones de diseño quedan escritas,** con sus riesgos y cómo cerrarlos.
- **Un solo comando arranca las cinco piezas** en Windows, en el orden correcto.

**Seguridad**

- Contraseñas con BCrypt y política de contraseñas fuerte.
- Confirmación por correo; los enlaces de recuperación son de un solo uso, caducan y se guardan cifrados.
- Token de sesión opaco que los servicios validan entre sí, y doble factor con Google Authenticator.
- La tarjeta va del navegador a Stripe: la clave secreta solo la tiene un servicio.

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/ui-titulo-cifras-oscuro.png"><img src="assets/ui-titulo-cifras-claro.png" alt="En cifras" width="100%"></picture>

<img src="assets/ui-cifras.png" alt="5 piezas que se hablan: tres servicios en Spring Boot y dos webs en Angular · 154 clases en Java entre los backends y el simulador · 25 clases de pruebas en Java, más pruebas E2E con Cucumber y Playwright" width="100%">

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/ui-titulo-capturas-oscuro.png"><img src="assets/ui-titulo-capturas-claro.png" alt="Capturas" width="100%"></picture>

<table>
  <tr><td width="50%"><img src="assets/captura-1.jpg" alt="Alquilar: la estación más cercana, sus bicis con la batería de cada una y el mapa de Ciudad Real"></td><td width="50%"><img src="assets/captura-2.jpg" alt="Alquiler en curso: la bici 0026 va hacia Calle Noruega y se devuelve sola al llegar"></td></tr>
  <tr><td align="center"><sub>Alquilar: la estación más cercana, sus bicis con la batería de cada una y el mapa de Ciudad Real</sub></td><td align="center"><sub>Alquiler en curso: la bici 0026 va hacia Calle Noruega y se devuelve sola al llegar</sub></td></tr>
  <tr><td width="50%"><img src="assets/captura-3.jpg" alt="Panel del ayuntamiento: el mapa en directo con las estaciones y las bicis que mueve el simulador"></td><td width="50%"><img src="assets/captura-4.jpg" alt="Las estaciones de la ciudad por distancia y la ruta andando hasta la elegida"></td></tr>
  <tr><td align="center"><sub>Panel del ayuntamiento: el mapa en directo con las estaciones y las bicis que mueve el simulador</sub></td><td align="center"><sub>Las estaciones de la ciudad por distancia y la ruta andando hasta la elegida</sub></td></tr>
  <tr><td width="50%"><img src="assets/captura-5.jpg" alt="Crear cuenta: alta con firma, confirmación por correo y política de contraseñas"></td><td width="50%"><img src="assets/ui-movil.jpg" alt="En el móvil: el alquiler en curso, con las pestañas abajo"></td></tr>
  <tr><td align="center"><sub>Crear cuenta: alta con firma, confirmación por correo y política de contraseñas</sub></td><td align="center"><sub>En el móvil: el alquiler en curso, con las pestañas abajo</sub></td></tr>
</table>

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/ui-titulo-aprendi-oscuro.png"><img src="assets/ui-titulo-aprendi-claro.png" alt="Lo que aprendí" width="100%"></picture>

<img src="assets/ui-aprendi.png" alt="Lo que aprendí: A diseñar servicios que dependen unos de otros: qué hacer cuando uno se cae, cómo comprobar la sesión entre ellos y cómo evitar que dos personas se lleven la misma bicicleta." width="100%">

<br>

<a href="https://portfolio-miguellcruzz.vercel.app"><img src="assets/ui-pie.png" alt="Miguel Cruz · Escaparate de BiciMunicipal · miguel.digitaltech.ai@gmail.com" width="100%"></a>

<p align="center">
<a href="https://portfolio-miguellcruzz.vercel.app"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/ui-boton-portfolio-lleno-oscuro.png"><img src="assets/ui-boton-portfolio-lleno-claro.png" alt="Portfolio" height="44"></picture></a>
&nbsp;
<a href="https://www.linkedin.com/in/miguellcruzz-7b6874378"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/ui-boton-linkedin-oscuro.png"><img src="assets/ui-boton-linkedin-claro.png" alt="LinkedIn" height="44"></picture></a>
&nbsp;
<a href="https://github.com/MiguellCruzz"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/ui-boton-github-oscuro.png"><img src="assets/ui-boton-github-claro.png" alt="GitHub" height="44"></picture></a>
&nbsp;
<a href="mailto:miguel.digitaltech.ai@gmail.com"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/ui-boton-correo-oscuro.png"><img src="assets/ui-boton-correo-claro.png" alt="Correo" height="44"></picture></a>
</p>

<div align="center">

<sub>© 2026 Miguel Cruz Ureña. **Todos los derechos reservados.** Las imágenes, el vídeo y los textos de este repositorio no se pueden copiar ni reutilizar sin permiso. Más detalles en [`LICENSE`](LICENSE).</sub>

</div>
