<p align="center">
  <img src="assets/banner.jpg" alt="BiciMunicipal: Alquiler de bicis eléctricas para ayuntamientos" width="100%">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Trabajo%20de%20la%20carrera-2D5BE3?style=for-the-badge" alt="Trabajo de la carrera">
</p>

<p align="center">
  <a href="#para-qué-sirve">Para qué sirve</a> ·
  <a href="#en-vídeo">En vídeo</a> ·
  <a href="#arquitectura">Arquitectura</a> ·
  <a href="#cómo-está-organizado">Organización</a> ·
  <a href="#lenguajes-y-tecnologías">Tecnologías</a> ·
  <a href="#cómo-se-trabaja">Cómo se trabaja</a> ·
  <a href="#capturas">Capturas</a>
</p>

> [!IMPORTANT]
> **Esto es un escaparate.** El código de BiciMunicipal es privado. Aquí está todo lo demás: para qué sirve, cómo está hecho, cómo está organizado, con qué tecnologías, capturas y un vídeo. Si estás en un proceso de selección y quieres ver el código, [escríbeme](mailto:miguel.digitaltech.ai@gmail.com) y te doy acceso.

<p align="center">
  <img src="assets/mockup.jpg" alt="BiciMunicipal en el escritorio y en el móvil" width="94%">
</p>

## Qué es

**BiciMunicipal** · Alquiler de bicis eléctricas para ayuntamientos. Una web para el ciudadano, otra para el ayuntamiento, dos backends y un simulador que mueve las bicis por calles reales.

<table>
  <tr><td><b>Mi papel</b></td><td>Backends, simulador y las dos webs</td></tr>
  <tr><td><b>Cuándo</b></td><td>Septiembre – diciembre 2026</td></tr>
  <tr><td><b>Contexto</b></td><td>Tecnologías y Sistemas Web · UCLM</td></tr>
  <tr><td><b>Estado</b></td><td>Trabajo de la carrera</td></tr>
</table>

### El problema

La asignatura pedía un sistema de alquiler de bicicletas eléctricas para ayuntamientos, con pagos, mapas y varios servicios que dependen unos de otros. El reto era que todo funcionara junto y aguantara cuando un servicio externo falla.

## Para qué sirve

| Quién | Qué hace con él |
| --- | --- |
| **El ayuntamiento** | Carga su municipio, ubica las estaciones, compra bicicletas con Stripe, las reparte y sigue en directo las que están en marcha. |
| **El ciudadano** | Se da de alta con un pago único, alquila una bici en la estación donde está y consulta su historial. |
| **El simulador** | Mueve cada bici alquilada por una ruta real hasta otra estación y la devuelve sola al llegar. |

## En vídeo

<p align="center">
  <img src="assets/recorrido.gif" alt="Recorrido por BiciMunicipal" width="92%">
  <br>
  <sub>Recorrido de medio minuto. <a href="https://miguellcruzz.github.io/Escaparate-BiciMunicipal/assets/recorrido.mp4">Ver el vídeo en alta calidad</a>.</sub>
</p>

> [!NOTE]
> Las capturas usan usuarios de prueba y coordenadas de prueba. No incluyo la pantalla del código QR del doble factor.

## Qué hice

- **Cinco piezas que se hablan por API:** usuarios, y estaciones con sus alquileres, en Spring Boot con MySQL; un simulador; y dos webs en Angular, la del ciudadano y la del ayuntamiento.
- **El ciudadano ve en el mapa la estación más cercana** con sus bicis y su batería. Al alquilar, el simulador lleva la bici por rutas reales de CartoCiudad y la devuelve sola al llegar.
- **El panel del ayuntamiento sigue en directo las bicis en marcha** por WebSocket, y compra bicicletas nuevas con Stripe en modo de prueba.
- **Seguridad:** contraseñas con BCrypt, un token de sesión que los servicios validan entre sí y segundo factor con Google Authenticator.
- **Sin carreras:** si dos personas alquilan la misma bici a la vez, solo una lo consigue, y cada fallo de un servicio externo tiene su respuesta prevista.
- **Pruebas de extremo a extremo** con Cucumber y Playwright: un navegador real alquila una bici, comprueba que el simulador la mueve y la deja como estaba.

## Arquitectura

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

## Cómo está organizado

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

## Lenguajes y tecnologías

<p align="center"><img src="assets/lenguajes.png" alt="Reparto de lenguajes del código" width="100%"></p>

<sub>Java en los tres servicios de Spring Boot; TypeScript, HTML y CSS en las dos webs de Angular.</sub>

| | |
| --- | --- |
| **Servicios** | Java 21 y Spring Boot (MVC, Data JPA, Validation, Mail y WebSocket), documentados con Swagger |
| **Webs** | Angular 18, TypeScript y RxJS, mapas con Leaflet, Stripe.js y QR para el doble factor |
| **Datos** | MySQL, una base por servicio; H2 en memoria para las pruebas |
| **Servicios externos** | CartoCiudad (rutas y municipios), IDEE (direcciones), OpenStreetMap, Stripe en modo de prueba y SMTP |
| **Pruebas** | JUnit 5, Mockito y MockMvc, Cucumber, Jasmine y Karma, Playwright para extremo a extremo y JMeter para rendimiento |

<p>
  <img src="https://img.shields.io/badge/Angular-2D5BE3?style=for-the-badge&logo=angular&logoColor=white" alt="Angular">
  <img src="https://img.shields.io/badge/Spring%20Boot-2D5BE3?style=for-the-badge&logo=springboot&logoColor=white" alt="Spring Boot">
  <img src="https://img.shields.io/badge/Java-2D5BE3?style=for-the-badge&logo=openjdk&logoColor=white" alt="Java">
  <img src="https://img.shields.io/badge/MySQL-2D5BE3?style=for-the-badge&logo=mysql&logoColor=white" alt="MySQL">
  <img src="https://img.shields.io/badge/TypeScript-2D5BE3?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript">
  <img src="https://img.shields.io/badge/Leaflet-2D5BE3?style=for-the-badge&logo=leaflet&logoColor=white" alt="Leaflet">
  <img src="https://img.shields.io/badge/Stripe-2D5BE3?style=for-the-badge&logo=stripe&logoColor=white" alt="Stripe">
  <img src="https://img.shields.io/badge/Playwright-2D5BE3?style=for-the-badge" alt="Playwright">
</p>

## Cómo se trabaja

- **Cada servicio se prueba solo:** base de datos en memoria y los demás servicios sustituidos por dobles.
- **Escenarios en lenguaje natural** con Cucumber, pruebas de extremo a extremo con un navegador real y una prueba de rendimiento con JMeter.
- **Las decisiones de diseño quedan escritas,** con sus riesgos y cómo cerrarlos.
- **Un solo comando arranca las cinco piezas** en Windows, en el orden correcto.

### Seguridad

- Contraseñas con BCrypt y política de contraseñas fuerte.
- Confirmación por correo; los enlaces de recuperación son de un solo uso, caducan y se guardan cifrados.
- Token de sesión opaco que los servicios validan entre sí, y doble factor con Google Authenticator.
- La tarjeta va del navegador a Stripe: la clave secreta solo la tiene un servicio.

## En cifras

<table>
  <tr>
    <td align="center" width="33%"><h1>5</h1><sub>piezas que se hablan: tres servicios en Spring Boot y dos webs en Angular</sub></td>
    <td align="center" width="33%"><h1>154</h1><sub>clases en Java entre los backends y el simulador</sub></td>
    <td align="center" width="33%"><h1>25</h1><sub>clases de pruebas en Java, más pruebas E2E con Cucumber y Playwright</sub></td>
  </tr>
</table>

## Capturas

<table>
  <tr><td width="50%"><img src="assets/captura-1.jpg" alt="Alquilar: la estación más cercana, sus bicis con la batería de cada una y el mapa de Ciudad Real"></td><td width="50%"><img src="assets/captura-2.jpg" alt="Alquiler en curso: la bici 0026 va hacia Calle Noruega y se devuelve sola al llegar"></td></tr>
  <tr><td align="center"><sub>Alquilar: la estación más cercana, sus bicis con la batería de cada una y el mapa de Ciudad Real</sub></td><td align="center"><sub>Alquiler en curso: la bici 0026 va hacia Calle Noruega y se devuelve sola al llegar</sub></td></tr>
  <tr><td width="50%"><img src="assets/captura-3.jpg" alt="Panel del ayuntamiento: el mapa en directo con las estaciones y las bicis que mueve el simulador"></td><td width="50%"><img src="assets/captura-4.jpg" alt="Las estaciones de la ciudad por distancia y la ruta andando hasta la elegida"></td></tr>
  <tr><td align="center"><sub>Panel del ayuntamiento: el mapa en directo con las estaciones y las bicis que mueve el simulador</sub></td><td align="center"><sub>Las estaciones de la ciudad por distancia y la ruta andando hasta la elegida</sub></td></tr>
  <tr><td width="50%"><img src="assets/captura-5.jpg" alt="Crear cuenta: alta con firma, confirmación por correo y política de contraseñas"></td></tr>
  <tr><td align="center"><sub>Crear cuenta: alta con firma, confirmación por correo y política de contraseñas</sub></td></tr>
</table>

<p align="center"><img src="assets/movil-7.jpg" alt="En el móvil: el alquiler en curso, con las pestañas abajo" width="300"><br><sub>En el móvil: el alquiler en curso, con las pestañas abajo</sub></p>

## Lo que aprendí

> A diseñar servicios que dependen unos de otros: qué hacer cuando uno se cae, cómo comprobar la sesión entre ellos y cómo evitar que dos personas se lleven la misma bicicleta.

## Licencia

© 2026 Miguel Cruz Ureña. **Todos los derechos reservados.** Las imágenes, el vídeo y los textos de este repositorio no se pueden copiar ni reutilizar sin permiso. Más detalles en [`LICENSE`](LICENSE).

---

<p align="center">
  <a href="https://portfolio-miguellcruzz.vercel.app"><b>Portfolio</b></a> ·
  <a href="https://www.linkedin.com/in/miguellcruzz-7b6874378"><b>LinkedIn</b></a> ·
  <a href="https://github.com/MiguellCruzz"><b>GitHub</b></a> ·
  <a href="mailto:miguel.digitaltech.ai@gmail.com"><b>Correo</b></a>
  <br><sub>Hecho por Miguel Cruz Ureña · Ingeniería Informática (Tecnologías de la Información), UCLM</sub>
</p>
