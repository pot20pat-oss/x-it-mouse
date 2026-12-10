# X-IT Mouse

[Français](README.md) · [English](README.en.md) · **Español** · [Deutsch](README.de.md)

**Reasignación de ratón portable y gratuita para Windows: por ratón físico, sin cuenta, sin telemetría, ~4 MB.**

X-IT Mouse distingue tus ratones: cada ratón *físico* (mediante Raw Input) tiene su propia asignación de botones, sus propios perfiles por aplicación, un anillo de acciones, gestos, una capa HyperShift y un editor de macros completo (tecla simple, combinación, pulsar, mantener — duración fija o *hasta que sueltes el botón* —, soltar, clic, pausa, texto, repetición/disparo automático). Sin instalador, sin registro, sin nube: descomprime, ejecuta, borra la carpeta para desinstalar.

![Pantalla de botones — G502 X Plus](images/boutons-g502.png)
![Editor de macros](images/editeur-macros.png)

---

## ¿Por qué este?

- **4 MB**, portable: un solo exe, sin instalador, sin servicio.
- **Sin cuenta, sin telemetría, sin conexión de red.** La configuración es un archivo local, en tu equipo.
- **Perfiles por aplicación Y por ratón**, con cambio automático según el programa activo.
- **Macros avanzadas**: tecla simple, combinación, pulsar, mantener (duración fija o hasta que sueltes el botón), soltar, clic, pausa, texto escrito, vibración háptica; modos de repetición (una vez, N veces, mientras se mantiene, alternar) y botón de prueba.
- **Anillo de acciones** (con carpetas y programas), **gestos** en 5 direcciones, **capa HyperShift**.
- Interfaz oscura (por ahora en francés), con foto del ratón en la que se puede hacer clic: clic en un nombre y el botón se ilumina; clic en el botón y el nombre se selecciona.

## Descarga

Consulta las **Releases**: descomprime `X-IT-Mouse-1.02.zip` y ejecuta `IxItMouse.exe`. El archivo LÉEME incluido en el archivo comprimido lo explica todo, incluidas las advertencias siguientes.

## Requisitos y límites conocidos (la lista honesta)

- Solo **Windows 10/11 de 64 bits**.
- Reasignación básica: cualquier ratón. **Desvío completo** de los botones especiales (Atrás, Adelante, Gestos, anillo): un ratón Logitech compatible con **HID++** con receptor Bolt o Lightspeed. Desarrollado y probado en **MX Master 4** y **G502 X Plus**; otros modelos HID++ pueden funcionar, sin garantía.
- Mando virtual: se requiere el controlador **ViGEmBus** (por separado).
- El exe **no está firmado**: SmartScreen avisará en el primer inicio («Más información» → «Ejecutar de todas formas»). Las herramientas con ganchos de teclado/ratón a veces llaman la atención de los antivirus: es el mecanismo normal de la reasignación.
- Algunos juegos prohíben las macros y el disparo automático: úsalo bajo tu propia responsabilidad en juego competitivo.
- Consumo de memoria medido en el equipo del autor: unos 180 MB en funcionamiento.

## Hoja de ruta (breve)

- Probar más modelos HID++ a medida que lleguen comentarios.
- Traducción al inglés de la interfaz (la herramienta es primero en francés).
- Correcciones a medida que se reporten errores.

## Errores e ideas

Abre una **issue** en este repositorio: modelo de ratón, receptor, versión de Windows, y lo que esperabas frente a lo que ocurrió.

## Licencia

Software **gratuito**. El archivo comprimido puede redistribuirse **intacto** (sin modificar). Se proporciona **sin ninguna garantía**, tal cual. El código fuente no se publica.

*X-IT Mouse no es un producto de Logitech ni está afiliado a Logitech.*
