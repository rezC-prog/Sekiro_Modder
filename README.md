# Sekiro Modder

Gestor gratuito y todo en uno para **Sekiro: Shadows Die Twice (PC, Steam 1.06)**. Permite administrar overhauls, skins de Lobo y personajes, armas, prótesis, copias de partidas y ajustes de jugabilidad desde una interfaz gráfica.

## Descarga

Descarga la última versión desde el apartado oficial de lanzamientos:
;
**[Descargar Sekiro Modder (Última versión)](https://github.com/rezC-prog/Sekiro_Modder/releases/latest)**


## Características principales

### Skins, Armas y Personajes
* **Motor por capas a nivel de archivo:** cambia trajes, armas y prótesis sin mezclar piezas (caras, pelos o brazos) de skins anteriores y restaura cualquier ranura al `(original)` incluso si usas mods mezclados.
* **Armario de 4 Formas in-game:** equipa hasta 4 skins distintas a la vez (Lobo, Shura, Viejo Shinobi de Ashina y Tengu) y cámbialas en cualquier Ídolo del Escultor sin cerrar el juego.
* **Conversor automático:** convierte skins entre las 4 Formas y adapta modelos de espada entre Kusabimaru y Hoja Mortal.
* **Personajes (interfaz dedicada):** gestiona skins de jefes y NPCs (`c1010` Genichiro, `c1050` Isshin, `c1060` Emma, etc.) de forma independiente.
* **Vista previa automática:** asigna tus propias capturas o extráelas automáticamente de los archivos `.dcx`.

### Mods, Overhauls y Nexus Mods
* **Soporte universal:** importa carpetas y comprimidos `.zip`, `.rar` (incluido RAR5) y `.7z` arrastrándolos sobre la ventana, con selector automático si el mod incluye varias variantes.
* **Directorio de Overhauls y esenciales:** acceso directo a los mods grandes más conocidos (*Resurrection*, *LMTSR*, *For The Sake of Ashina*, *Elden Arts*, *Randomizer*, *Weapon Wheel*, *Mod Engine* y *FPS Unlock and More*) con creación de perfiles aislados.
* **Vinculación con Nexus Mods:** detecta automáticamente el ID y la versión en descargas de Nexus y comprueba actualizaciones individualmente o por lotes.
* **Modo Vanilla en 1 clic:** pausa y reanuda todos tus mods, skins y personajes al instante sin perder tu orden ni tus listas.

### Jugabilidad, Partidas y Taller
* **Ajustes rápidos sin abrir Smithbox:** presets y deslizadores para emblemas espirituales, vida, postura, daño enemigo, poder de ataque y experiencia (XP), además de un editor avanzado de cualquier campo Paramdex XML.
* **Fusionador binario 3-way de `gameparam.parambnd.dcx`:** combina dos mods de jugabilidad tabla a tabla y fila a fila.
* **Partidas y Doctor `S0000.sl2`:** copias automáticas antes de aplicar mods, etiquetas, verificación y reparación de checksums MD5, transferencia de SteamID64 para partidas descargadas y clonado de ranuras (1–10).
* **Estudio de texturas y utilidades:** recoloreo de skins `.partsbnd.dcx` con vista previa en vivo, inspector binario `.dcx` para detectar archivos corruptos, optimizador UTF-16 de `GraphicsConfig.xml`, gestor de mods DLL (`chainDInput8DLLPath`), diagnóstico con auto-reparación y 5 temas visuales.

---

## Instalación y primeros pasos

1. **Instala Sekiro Mod Engine:** descarga *Sekiro Mod Engine* desde Nexus Mods y coloca `dinput8.dll` y `modengine.ini` junto a `sekiro.exe`.
2. **Instala Sekiro Modder:** ejecuta `SekiroModder_Setup_v1.0.0.exe`.
   > **Nota sobre Windows SmartScreen:** al ser una aplicación gratuita sin firma digital de pago, Windows puede mostrar la primera vez *"Windows protegió su PC"*. Pulsa **Más información → Ejecutar de todas formas**.
3. **Haz una copia de tu partida:** al abrir la app, entra en **Partidas** y pulsa **Hacer copia ahora**.
4. **Importa y juega:** arrastra tus mods a la ventana, equípalos y pulsa **▶ Jugar Sekiro**.

---

## Herramientas externas opcionales

No son obligatorias para usar skins, personajes, perfiles o overhauls, pero desbloquean funciones avanzadas si configuras su ruta en **Ajustes**:

| Herramienta | Para qué se utiliza |
| :--- | :--- |
| **WitchyBND** | Recoloreo de skins `.partsbnd.dcx`, auto-capturas, ajustes de Jugabilidad y fusión 3-way de `gameparam`. |
| **Smithbox (Paramdex XML)** | Provee las definiciones XML para editar tablas `.param` de forma segura desde la pestaña *Jugabilidad*. |
| **texconv (DirectXTex)** | Lectura y guardado de texturas `.dds` en formato BC7. |
| **Sekiro FPS Unlock and More** | Se puede lanzar automáticamente junto al juego desde el botón *Jugar Sekiro*. |

---

## Datos de usuario y soporte

* **Ubicación de tus datos (modo instalado):** `%LOCALAPPDATA%\SekiroModder` (accesible desde **Ajustes → Abrir carpeta de datos**). Desinstalar o actualizar la app no borra tus mods ni tus copias de partida.
* **Resolución de problemas:** usa **Ajustes → Comprobar salud y reparar problemas**. Si necesitas ayuda, abre un *Issue* adjuntando el archivo `sekiro_modder.log` (**Ajustes → Abrir logs de soporte**).

---

## Licencia y aviso legal

Distribuido gratuitamente bajo licencia **MIT**.

Sekiro Modder es una herramienta independiente creada por la comunidad. No está afiliada ni respaldada por FromSoftware ni Activision. Este proyecto no incluye archivos originales de *Sekiro: Shadows Die Twice*, mods de terceros ni binarios de herramientas externas.
