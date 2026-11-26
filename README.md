# GiveUp.exe

> Podría estar haciendo algo productivo.

**GiveUp.exe** es un proyecto experimental nacido de la curiosidad, el aburrimiento y las ganas de complicar innecesariamente algo que, en principio, debería ser bastante sencillo: hacer Rickroll a alguien.

La idea es llevar ese concepto hasta límites absurdos, creando un programa que agrupe diferentes bromas, efectos y funcionalidades que probablemente no tengan ninguna utilidad real, pero que técnicamente pueden resultar bastante interesantes de desarrollar.

Además, este proyecto tiene otro propósito: aprender C++ haciendo algo más interesante que imprimir «Hello World» por enésima vez.

En lugar de limitarme a realizar ejercicios independientes, quiero convertir el desarrollo en una colección de pequeños retos técnicos. Cada funcionalidad tendrá su propio propósito y, siempre que tenga sentido, estará organizada en módulos independientes.

Esto permitirá experimentar con arquitectura de software, programación orientada a objetos, gestión de memoria, interacción con Windows, manejo de archivos y otros conceptos que todavía tengo bastante por aprender.

El proyecto irá creciendo, cambiando y probablemente complicándose más de lo necesario. Básicamente, lo habitual cuando uno tiene una idea que podría resolver en veinte líneas, pero decide que necesita una arquitectura modular.

**En definitiva: aprender C++ construyendo algo que probablemente nunca debería haber existido.**

---

## ¿Qué es GiveUp.exe?

GiveUp.exe es un proyecto experimental desarrollado en C++ cuyo propósito es llevar una idea tan absurda como hacer Rickroll a alguien hasta límites innecesariamente complejos y creativos.

La idea surgió porque en clase acostumbraba a crear pequeños programas para gastar bromas a mis compañeros. Algunos imitaban el comportamiento de un malware, aprovechando diferentes características de Windows para llevar las bromas bastante lejos. Eso sí, siempre intentaba incorporar alguna forma de evitar daños en los equipos o revertir los cambios realizados. Tampoco se trata de convertir una broma en una incidencia técnica.

GiveUp.exe nace como una evolución de aquellas pequeñas creaciones, pero con una arquitectura más organizada, modular y escalable.

La intención es desarrollar un programa que agrupe diferentes funcionalidades, efectos y pequeñas bromas, simulando determinados comportamientos propios de un malware personalizable. Cada módulo tendrá sus propias funciones y opciones de configuración, permitiendo modificar su comportamiento sin tener que tocar el resto del programa.

Pero detrás de toda esta tontería hay un objetivo bastante más serio: **aprender C++ de una forma diferente.**

Quiero utilizar el proyecto para investigar, probar cosas, equivocarme y entender cómo funcionan realmente determinados mecanismos del sistema operativo. Cada funcionalidad será una excusa para enfrentarme a un problema técnico nuevo.

No pretendo crear un producto comercial ni una herramienta que vaya a solucionar los problemas de la humanidad. Es un laboratorio personal para aprender, experimentar y, de paso, desarrollar algo que tenga bastante más gracia que una colección de ejercicios sueltos.

### Sobre el desarrollo

Mi experiencia con C++ es prácticamente nula. Vengo principalmente de Python y todavía tengo bastante que aprender sobre el lenguaje, sus particularidades y las posibilidades que ofrece.

Por eso, no espero que el proyecto tenga una arquitectura perfecta desde el primer día. Seguramente habrá decisiones que terminen cambiando, código que tenga que reescribir y alguna que otra solución que, vista unas semanas después, me haga preguntarme qué demonios estaba pensando.

Cualquier feedback constructivo, sugerencia, crítica técnica o propuesta de mejora será bienvenida. Especialmente si sirve para mejorar la arquitectura, las buenas prácticas o la calidad del código.

---

## Características principales

GiveUp.exe está planteado como un programa modular y personalizable que imita determinados comportamientos propios de un malware, pero sin tener como finalidad robar información, obtener credenciales, espiar al usuario o comprometer sistemas ajenos.

La idea es disponer de un núcleo que se encargue de organizar y gestionar diferentes módulos, cada uno con sus propias funcionalidades.

Entre las características que se quieren incorporar están:

- **Arquitectura modular:** funcionalidades independientes que puedan desarrollarse y ejecutarse por separado.
- **Personalización:** posibilidad de modificar parámetros, mensajes, recursos y comportamiento de los módulos.
- **Efectos visuales:** modificaciones y efectos relacionados con el escritorio y la interfaz de Windows.
- **Automatización de bromas:** ejecución de diferentes acciones y eventos configurables.
- **Simulación de malware:** imitación de comportamientos típicos de malware con fines experimentales.
- **Gestión de archivos:** creación y modificación de archivos de prueba, con límites y mecanismos de restauración.
- **Sistema de eventos:** comunicación entre módulos y activación de funcionalidades mediante eventos.
- **Configuración centralizada:** gestión de opciones y ajustes desde un único punto.
- **Compatibilidad:** desarrollo inicial orientado a Windows, dejando abierta la posibilidad de adaptarlo a otros sistemas operativos.
- **Aprendizaje práctico:** utilizar cada módulo como una oportunidad para investigar y experimentar con diferentes características de C++.

No todas estas características estarán disponibles desde la primera versión. Algunas todavía están sobre el papel y otras dependerán de cómo termine planteándose la arquitectura.

### Aviso importante

Aunque GiveUp.exe no está concebido para robar datos, obtener credenciales ni comprometer sistemas ajenos, eso no significa que todas sus funcionalidades sean inofensivas.

Algunos módulos pueden realizar acciones potencialmente destructivas o alterar el comportamiento habitual del equipo. Por tanto, conviene saber qué se está ejecutando antes de ponerse a hacer experimentos.

Se recomienda utilizar máquinas virtuales o entornos de pruebas, revisar la configuración de cada módulo y mantener copias de seguridad de los archivos importantes.

Siempre que sea posible, las funcionalidades deberán incorporar límites de ejecución, mecanismos para detenerlas y opciones para revertir los cambios realizados.

**Si decides ejecutar algo que puede modificar tu sistema, al menos procura saber qué demonios hace.**

---

## Arquitectura

<badge color="warning">Pendiente</badge>

Este apartado se completará cuando exista una primera implementación del núcleo del programa.

La idea inicial es disponer de un componente principal (*Core*) encargado de organizar los módulos, gestionar su configuración y controlar su ejecución.

Cuando haya código suficiente, se documentarán aspectos como:

- Organización general del programa.
- Funcionamiento del núcleo principal.
- Carga y gestión de módulos.
- Comunicación entre componentes.
- Sistema de eventos.
- Gestión de errores y excepciones.
- Configuración general.

Por ahora, la arquitectura está por definir. Primero habrá que conseguir que el programa haga algo antes de ponerse a dibujar diagramas de una infraestructura que todavía no existe.

---

## Módulos

<badge color="warning">Pendiente</badge>

Aquí se documentarán los módulos que estén realmente implementados e integrados en GiveUp.exe.

Cada módulo tendrá su propia descripción, funcionamiento, opciones de configuración y posibles dependencias.

Las ideas que todavía no se hayan desarrollado permanecerán en el apartado siguiente. No tiene mucho sentido documentar como terminada una funcionalidad que todavía no ha pasado de ser una idea.

---

## Ideas para módulos

Esta sección recoge algunas de las ideas iniciales para GiveUp.exe. No son funcionalidades definitivas: pueden cambiar, ampliarse, dividirse en varios módulos o terminar descartándose si durante el desarrollo aparece una forma mejor de hacerlas.

### Remaping

Módulo destinado a la creación y organización automatizada de directorios y archivos personalizados.

La idea es permitir generar estructuras de carpetas, archivos con nombres configurables y contenido personalizado mediante plantillas.

**Queda por ver:**
- Formatos de archivo compatibles.
- Sistema de plantillas y contenido.
- Personalización de nombres y directorios.
- Límites de creación y mecanismos de limpieza.

### Cursor

Módulo orientado a experimentar con los efectos visuales y la interacción con el escritorio de Windows.

Una de las ideas iniciales consiste en modificar la orientación de la pantalla en determinados intervalos o mediante acciones configurables, provocando situaciones visualmente bastante incómodas.

**Queda por ver:**
- Efectos visuales disponibles.
- Sistema de activación.
- Compatibilidad con diferentes configuraciones de pantalla.
- Mecanismo para restaurar la configuración original.

### FakeRansomware

Módulo que simula visualmente determinados comportamientos asociados al ransomware, sin implementar cifrado real ni impedir el acceso a los archivos originales.

La idea inicial consiste en generar estructuras de directorios y archivos de prueba con nombres y contenidos personalizados, utilizando referencias a Rick Astley y otros elementos relacionados con la temática del proyecto.

**Queda por ver:**
- Estructura de directorios generada.
- Tipos de archivos de prueba.
- Personalización de nombres y contenidos.
- Límites de generación.
- Sistema de limpieza y restauración.

### RickKeylogger

Módulo experimental inspirado en los keyloggers, pero orientado a utilizar determinadas entradas del usuario como desencadenantes de bromas.

La propuesta consiste en asociar acciones concretas a combinaciones de teclas configurables. Por ejemplo, abrir una página o reproducir un vídeo cuando se detecte una combinación determinada.

No se plantea almacenar, registrar ni transmitir las pulsaciones del usuario.

**Queda por ver:**
- Sistema de detección de combinaciones de teclas.
- Acciones asociadas a cada combinación.
- Configuración de los desencadenantes.
- Compatibilidad con Windows.

### Cambiar el fondo

Módulo encargado de modificar el fondo de escritorio de Windows.

La idea inicial es establecer imágenes relacionadas con Rick Astley como fondo de pantalla, permitiendo seleccionar los recursos y configurar cuándo se aplican.

**Queda por ver:**
- Formatos de imagen compatibles.
- Selección y almacenamiento de recursos.
- Sistema de restauración del fondo original.
- Opciones de personalización.

### Pop Up

Módulo encargado de generar ventanas emergentes con mensajes personalizados.

Se plantea mostrar frases, fragmentos de letras y mensajes relacionados con Rick Astley, permitiendo configurar su contenido, frecuencia y apariencia.

**Queda por ver:**
- Personalización de mensajes.
- Diseño y apariencia de las ventanas.
- Frecuencia de aparición.
- Límites de ejecución.
- Mecanismo para detener el módulo.

---

## Requisitos

<badge color="warning">Pendiente</badge>

Aquí se especificarán los requisitos necesarios para ejecutar GiveUp.exe.

Queda por determinar:

- Sistemas operativos compatibles.
- Arquitectura del sistema (x64, x86, etc.).
- Compilador y versión necesarios.
- Bibliotecas externas.
- Dependencias de ejecución.

El desarrollo inicial estará orientado a Windows 11, aunque la compatibilidad definitiva dependerá de las tecnologías utilizadas.

---

## Instalación

<badge color="warning">Pendiente</badge>

Se documentarán los pasos necesarios para preparar el entorno de desarrollo y obtener las herramientas necesarias para trabajar con el proyecto.

Se incluirán las instrucciones de instalación de las herramientas, compiladores y dependencias que se utilicen.

---

## Compilación

<badge color="warning">Pendiente</badge>

Este apartado explicará cómo compilar GiveUp.exe desde el código fuente en Windows 11.

Queda por documentar:

- Compilador utilizado.
- Herramientas de construcción.
- Dependencias necesarias.
- Configuración del proyecto.
- Comandos de compilación.
- Generación del ejecutable final.

---

## Uso

<badge color="warning">Pendiente</badge>

Se explicará cómo ejecutar GiveUp.exe y utilizar las funcionalidades disponibles.

Se incluirán ejemplos de ejecución, descripción de las opciones y recomendaciones para utilizar los módulos de forma controlada.

---

## Configuración

<badge color="warning">Pendiente</badge>

Aquí se explicará cómo personalizar el comportamiento general del programa y de cada módulo.

Se documentarán los parámetros disponibles, los archivos de configuración y la ubicación de los recursos utilizados.

---

## Estructura del proyecto

<badge color="warning">Pendiente</badge>

Se mostrará la organización de directorios y archivos una vez que exista una estructura estable.

Se explicará la finalidad de cada directorio, incluyendo el código fuente, los módulos, los recursos y los archivos de configuración.

---

## Demostraciones

<badge color="warning">Pendiente</badge>

Este apartado recogerá ejemplos visuales del funcionamiento de GiveUp.exe.

La idea es incluir capturas de pantalla, GIF y vídeos cortos de los diferentes módulos a medida que vayan estando disponibles.

---

## Hoja de ruta

<badge color="info">En planificación</badge>

Los objetivos iniciales de desarrollo son:

- [ ] Diseñar la arquitectura general del programa.
- [ ] Desarrollar una primera versión del núcleo (*Core*).
- [ ] Definir el sistema de módulos.
- [ ] Implementar un sistema básico de configuración.
- [ ] Desarrollar los primeros módulos experimentales.
- [ ] Incorporar mecanismos de control y restauración.
- [ ] Documentar el proceso de compilación y ejecución.
- [ ] Preparar una primera versión funcional.

Esta lista no es definitiva. Seguramente aparecerán nuevas ideas, cambiarán algunas prioridades y otras terminarán en el cementerio de funcionalidades que parecían buena idea a las tres de la mañana.

---

## Problemas conocidos

<badge color="warning">Pendiente</badge>

Se documentarán los errores, limitaciones y problemas de compatibilidad que se detecten durante el desarrollo y las pruebas.

Cuando corresponda, se incluirán los pasos para reproducir cada problema y las posibles soluciones.

---

## Contribuciones

<badge color="warning">Pendiente</badge>

Se explicará cómo colaborar en el desarrollo del proyecto, proponer nuevas funcionalidades, informar de errores o sugerir mejoras.

Al tratarse de un proyecto personal y experimental, cualquier aportación técnica o crítica constructiva será bienvenida. No hace falta estar de acuerdo con todas las decisiones; de hecho, señalar una mala decisión antes de que termine convertida en veinte archivos suele ser bastante útil.

---

## Seguridad y uso responsable

GiveUp.exe es un proyecto experimental que imita determinados comportamientos de malware con fines educativos y de entretenimiento.

No tiene como objetivo robar información, obtener credenciales, espiar al usuario ni comprometer sistemas ajenos. Sin embargo, algunas funcionalidades pueden modificar el entorno de ejecución o realizar acciones potencialmente destructivas.

Por tanto:

- Utiliza preferiblemente máquinas virtuales o entornos de pruebas.
- No ejecutes el programa en equipos sobre los que no tengas autorización.
- Revisa las opciones de cada módulo antes de activarlo.
- Limita las operaciones sobre archivos a directorios de prueba.
- Establece límites de ejecución y mecanismos de interrupción.
- Mantén copias de seguridad de los datos importantes.
- Utiliza mecanismos de restauración siempre que estén disponibles.

**Que el programa sea una broma no significa que Windows tenga que tomárselo como tal.**

El uso del programa queda bajo la responsabilidad de quien lo ejecuta.

---

## Créditos

<badge color="warning">Pendiente</badge>

Se incluirán los colaboradores, bibliotecas externas, herramientas utilizadas y recursos de terceros incorporados al proyecto.

---

## Licencia

<badge color="warning">Pendiente</badge>

La licencia se decidirá cuando se determine cómo se distribuirá el código fuente y bajo qué condiciones podrá utilizarse, modificarse o redistribuirse.
