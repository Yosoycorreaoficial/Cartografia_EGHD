# Trazado de umbrales

## Cartografía situada del Espacio Geográfico Híbrido Digital

**Bienvenida, bienvenido.**

Este repositorio reúne un instrumento para observar las fronteras digitales que se viven dentro de una vivienda. El proyecto parte de una pregunta geográfica sencilla: ¿qué objetos conectados habitan una casa, de qué cuentas dependen y por qué líneas telefónicas se recupera el acceso a esas cuentas?

El acompañante principal es el [`Censo_EGHD_v2.8.html`](Censo_EGHD_v2.8.html), un archivo autónomo que puede abrirse en cualquier navegador moderno. No requiere instalar programas ni mantener una conexión a internet: registra el levantamiento en el equipo donde se abre y permite decidir cuándo exportarlo o compartirlo.

## Qué propone el proyecto

Las cartografías digitales suelen describir la infraestructura desde arriba: cables submarinos, nodos, centros de datos, geolocalización por IP o mediciones de latencia. Ese punto de vista permite conocer redes de gran escala, pero no alcanza el lugar donde sus fronteras se experimentan cotidianamente: la vivienda.

**Trazado de umbrales** invierte esa dirección de observación. En lugar de descender desde la infraestructura hacia el hogar, propone subir desde el hogar hacia las dependencias que lo conectan con otras infraestructuras y plataformas.

El instrumento organiza la observación en relaciones concretas:

- qué objetos conectados hay en el hogar;
- dónde están y cómo llegaron a quien los usa;
- qué cuentas necesitan para funcionar o configurarse;
- qué roles son titulares de las cuentas, usan cada equipo y usan cada cuenta en cada equipo;
- qué líneas telefónicas reciben los códigos de recuperación;
- qué aparatos comparten sesiones;
- qué queda sin conocer y por qué.

La vista **Red doméstica de cuentas y equipos** resume cuentas con sesión por equipo, plataformas distintas, cuentas presentes en varios equipos y los roles asociados. En la ficha de cada equipo se puede registrar qué roles usan cada cuenta en ese equipo, sin confundirlos con el titular de la cuenta ni con quien usa el equipo. Es un inventario de sesiones y dependencias declaradas: no mide tráfico.

El resultado no pretende estimar una población ni representar al país. Un hogar es un caso: el trabajo ofrece un procedimiento reproducible para comparar formas situadas de dependencia digital.

## Cómo funciona el censo

La herramienta guía un recorrido por siete etapas:

1. **Contexto del hogar**: fecha, tipo de vivienda, habitantes y forma de acceso a internet.
2. **Punto de entrada**: módem, enrutador, extensores y equipo proporcionado por el proveedor.
3. **Inventario de memoria**: dispositivos encontrados recorriendo la vivienda.
4. **Contraste con el enrutador**: diferencia entre lo que se recordó y lo que aparece conectado.
5. **Líneas telefónicas**: titular, usuario, dispositivo y función de recuperación.
6. **Plataformas y cuentas**: dependencias entre cuentas, líneas y aparatos.
7. **Resumen y exportación**: preguntas abiertas, indicadores, revisiones de coherencia y archivos descargables.

Cada dato puede conservar su estatus epistemológico:

- **registrado**: observado directamente sobre el objeto;
- **declarado**: dicho por una persona o mostrado por una interfaz;
- **inferido**: deducido a partir de otros datos;
- **medido**: obtenido mediante un instrumento técnico;
- **desconocido**: nadie sabe cómo obtenerlo, con el motivo registrado.

«No sé» no se considera una falla del levantamiento. Puede revelar una zona real de indeterminación: una configuración oculta, un equipo que otro habitante controla o un objeto que no permite inspeccionarlo.

## Qué puede hacerse visible

El documento base describe tres patrones encontrados en cinco hogares mexicanos estudiados durante el desarrollo del instrumento:

- **Concentración del acceso:** varias plataformas pueden depender de una sola cuenta puerta.
- **Disociación de la recuperación:** una cuenta puede pertenecer a una persona y recuperarse en el teléfono de otra.
- **Opacidad del punto de entrada:** el objeto que sostiene físicamente la conexión doméstica suele ser el menos perteneciente al hogar y el menos inspeccionable.

La herramienta calcula indicadores descriptivos para cada caso, como densidad de conexión, opacidad declarada, porosidad, concentración, disociación contractual, saturación de sesiones y proporción de «no sé». Las cifras siempre acompañan su denominador y no deben interpretarse como porcentajes poblacionales.

## Uso

No requiere instalación ni conexión a internet.

1. Descarga el repositorio o conserva una copia local.
2. Abre [`Censo_EGHD_v2.8.html`](Censo_EGHD_v2.8.html) en un navegador moderno.
3. Recorre el hogar, preferentemente habitación por habitación.
4. Utiliza «no sé» cuando el dato no pueda inspeccionarse o declararse con certeza.
5. Desde la sección de resumen, exporta el JSON canónico o los cinco CSV.

La captura se guarda automáticamente en el `localStorage` del navegador. Para trasladarla a otro equipo, descarga el JSON y utiliza el botón **Cargar un JSON guardado**.

## Privacidad y consentimiento

El instrumento fue diseñado para mantener los datos bajo control del hogar.

- No tiene servidor ni transmisiones automáticas.
- Los datos permanecen en el navegador hasta que el usuario los exporta.
- No pide nombres propios, contraseñas, direcciones, números telefónicos, correos, claves de red ni números de cuenta.
- Los habitantes pueden registrarse por roles, como «adulto 1», «adulto 2» o «menor».

Antes del levantamiento conviene pedir consentimiento a las demás personas que viven en la casa. Los resultados individuales pueden revelar contextos identificables y no deben publicarse de forma abierta sin una decisión explícita.

## Archivos disponibles

- [`Censo_EGHD_v2.8.html`](Censo_EGHD_v2.8.html): aplicación autónoma de captura y resumen.
- [`Trazado_de_umbrales_preprint.docx`](Trazado_de_umbrales_preprint.docx): documento de trabajo y propuesta metodológica.
- [`favicon.svg`](favicon.svg): icono de la aplicación.
- [`LICENSE`](LICENSE): GNU Affero General Public License, versión 3.

## Datos exportados

- **JSON**: contiene el contexto, dispositivos, plataformas, cuentas, líneas, preguntas y sus relaciones.
- **Cinco CSV**: dispositivos, plataformas, líneas, preguntas y una tabla normalizada de relaciones cuenta–equipo–roles.

Los archivos JSON individuales no deben considerarse datos públicos: pueden contener información doméstica sensible incluso cuando no incluyen nombres o cuentas explícitas.

## Desarrollo del método

El instrumento pasó por siete versiones. Las correcciones surgieron al levantar hogares reales y revisar qué no sabía preguntar la versión anterior.

Las modificaciones centrales fueron:

- registrar qué línea respalda cada plataforma;
- separar los sensores de un dispositivo;
- representar la relación muchos-a-muchos entre cuentas y aparatos;
- permitir capturar la misma relación desde la cuenta y desde el dispositivo;
- distinguir el rol titular de la cuenta, el rol de quien usa el equipo y los roles que usan la cuenta en ese equipo;
- mostrar el conteo de cuentas y la red de relaciones por equipo, además de exportarla como tabla;
- incorporar controles de saturación y revisión de coherencia;
- mostrar los fallos del análisis sin ocultar la sección de resumen.

Esta lógica deja visible que la unidad desde la que se formula una pregunta puede alterar la respuesta. Mirar el aparato de frente no produce exactamente el mismo dato que seleccionar casillas dentro de una lista abstracta.

## Alcance y límites

El censo registra declaraciones y observaciones domésticas. No mide tráfico, no verifica sesiones iniciadas y no sustituye mediciones técnicas sobre la red.

Los cinco levantamientos descritos en el preprint se concentraron en dos zonas metropolitanas de México. El documento declara explícitamente sus sesgos: no representa hogares rurales, vivienda compartida, adultos mayores viviendo solos ni todos los objetos del internet de las cosas.

El proyecto busca ahora hogares deliberadamente distintos: vivienda rural, adultos mayores, vivienda compartida, hogares sin internet fijo y hogares con dispositivos conectados que deban incorporarse al análisis.

## Documento y cita

Juan Antonio Pulido Correa, **«Trazado de umbrales: un instrumento de censo doméstico para la cartografía situada del Espacio Geográfico Híbrido Digital»**, documento de trabajo, versión 1.0, 30 de diciembre de 2026.

> Pulido Correa, J. A. (2026). *Trazado de umbrales: un instrumento de censo doméstico para la cartografía situada del Espacio Geográfico Híbrido Digital* (documento de trabajo, v1.0). Academia.edu.

El desarrollo del instrumento, el análisis de los archivos y la redacción del documento se realizaron con asistencia de sistemas de inteligencia artificial generativa. El autor conserva la responsabilidad por el diseño conceptual, las decisiones metodológicas, los levantamientos y la versión final del texto.

## Licencia

- El código y los materiales complementarios de software están sujetos a **GNU Affero General Public License v3.0**. Consulta [`LICENSE`](LICENSE).
- El preprint declara **Creative Commons Atribución-NoComercial 4.0 Internacional (CC BY-NC 4.0)** para el documento y los materiales académicos.
