<p align="center">
  <img src="assets/images/logo/horizontal%20dorado.png" alt="Zafra" height="96">
</p>

<p align="center"><strong>Un juego narrativo de decisiones sobre gobernar una isla caribeña ficticia.</strong></p>

<p align="center">
  <img src="https://img.shields.io/badge/Flutter-3.x-0F1720?logo=flutter&logoColor=white" alt="Flutter">
  <img src="https://img.shields.io/badge/Dart-%3E%3D3.3.0-0F1720?logo=dart&logoColor=white" alt="Dart">
  <img src="https://img.shields.io/badge/Plataformas-6-BC8A3D" alt="Seis plataformas">
  <a href="../../releases/latest"><img src="https://img.shields.io/badge/latest_release-Releases-BC8A3D?logo=github" alt="Latest release"></a>
</p>

## Zafra, en una decisión

**Zafra** es un juego narrativo de decisiones para Flutter, inspirado en *Reigns* y *Lapse*. El jugador gobierna una isla caribeña ficticia y debe equilibrar las tensiones entre el pueblo, la economía, las relaciones exteriores y el aparato del Estado.

Cada carta presenta un dilema. Las decisiones modifican las estadísticas del gobierno, desbloquean personajes y pueden abrir caminos narrativos distintos. El objetivo es atravesar todas las eras sin permitir que ninguna estadística llegue a un extremo crítico.

## Estado actual del contenido

<table>
  <tr>
    <td align="center"><strong>37</strong><br>personajes</td>
    <td align="center"><strong>181</strong><br>cartas de era</td>
    <td align="center"><strong>8</strong><br>eventos</td>
    <td align="center"><strong>16</strong><br>finales narrativos</td>
  </tr>
</table>

- **37 personajes** con nombre, rol, biografía e ilustración asociada.
- **181 cartas de era** distribuidas entre seis etapas históricas.
- **226 cartas** en el catálogo principal: 181 de era, 16 capítulos de agua y puerto, una advertencia, 24 escenas de investigación, alianzas, vida cotidiana, historias personales y sucesión, y cuatro encuentros exclusivos de ruta.
- **8 eventos**, con 15 decisiones disponibles por evento; cada aparición usa cuatro en orden narrativo.
- **16 finales narrativos**, incluidos cinco desenlaces políticos especiales. El antiguo final de supervivencia se conserva para guardados anteriores.
- **Campaña:** seis actos y 40 escenas en orden, con decisiones que cambian pruebas, relaciones y desenlace.
- **Ilimitado:** sin final automático en el turno 96; crisis y asuntos cotidianos continúan mientras sobrevivas, con retirada voluntaria al cerrar la historia.
- Tres promesas de gobierno, confianza y rivalidades, agenda y crónica de las últimas 60 decisiones. Cada modo conserva su propia partida.
- Dificultades Historia, Normal y Desafío; fichas de relaciones; periódico entre actos; proyectos renovables en ilimitado y cierre con tres decisiones destacadas y pistas para otros finales. Consulta [las reglas y los guardados](docs/CAMPANA_Y_MODO_ILIMITADO.md).
- Mapa interactivo que refleja tus obras y políticas, seis interludios personales y un epílogo de cinco años después para los barrios, la Líder, el General y la Cantinera. Cinco ilustraciones vectoriales originales distinguen los finales políticos.
- Recursos gráficos y música incluidos en `assets/`.
- Guardado local del progreso, finales descubiertos y estadísticas globales.

### Eras

| Era | Cartas | Personajes que se incorporan |
| :--- | ---: | ---: |
| Fundacional | 32 | 12 |
| Consolidación | 30 | 7 |
| Crisis | 33 | 5 |
| Apertura | 29 | 3 |
| Contemporánea | 39 | 3 |
| Futurista | 18 | 6 |

El Creador funciona como personaje especial y puede aparecer en cualquier era.

## Cómo se juega

1. Lee el dilema de la carta actual.
2. Desliza la carta o elige una de las dos opciones.
3. Observa cómo cambia el equilibrio de las cuatro estadísticas: **Pueblo**, **Economía**, **Relaciones Exteriores** y **Aparato del Estado**.
4. Continúa gobernando, desbloquea nuevas eras y procura que ninguna estadística colapse.

Las cartas pueden tener condiciones, pesos de aparición, ramificaciones y efectos distintos según la opción elegida. Si una estadística llega a 0 o 100, el motor resuelve el final correspondiente. Si se alcanza el turno 96 sin colapso, después de jugar la era futurista, se obtiene **La isla resiste**.

El agua y el puerto atraviesan la partida con memoria de tus decisiones, compromisos visibles en la agenda y un epílogo propio. La agenda también muestra a qué personajes has respaldado. Las partidas anteriores conservan sus datos e incorporan la apertura narrativa al siguiente momento disponible.

El contenido usa `setFlags`/`clearFlags`, `favorsCharacter`, `memoryVariants` y `scheduleCards` (destino, título y plazo mínimo en decisiones). Los capítulos programados llevan `drawFromDeck: false`; respetan su era y dejan al menos dos decisiones cotidianas entre audiencias. La agenda se elimina al responder, por lo que reabrir el juego conserva los asuntos pendientes. [Cambios y validación de esta versión](docs/MEJORAS_NARRATIVAS_IMPLEMENTADAS.md).

## Requisitos

- Flutter estable con Dart `>=3.3.0 <4.0.0`.
- Un dispositivo o emulador configurado para la plataforma elegida.

## Ejecutar el proyecto

Desde la raíz del repositorio:

```bash
flutter pub get
flutter run
```

Para elegir un dispositivo concreto:

```bash
flutter devices
flutter run -d <id-del-dispositivo>
```

La aplicación incluye configuraciones para Android, iOS, Linux, macOS, Windows y Web, siempre que el entorno local tenga instalado el SDK correspondiente.

## Ejecutar las pruebas

```bash
flutter analyze
flutter test
```

La lógica principal del juego está separada de la interfaz y se prueba en `test/domain/`.

## Estructura del proyecto

```text
lib/
├── core/                 # Tema y utilidades comunes
├── data/                 # Modelos y repositorios de contenido JSON
├── domain/game_engine/   # Reglas, selección de cartas y finales
├── presentation/         # Pantallas y widgets de Flutter
└── services/             # Persistencia local y audio

assets/
├── cards/                # Contenido narrativo en JSON
├── images/               # Personajes, fondos, iconos, logos y finales
└── music/                # Música y efectos de sonido

test/                     # Pruebas unitarias y de widgets
docs/                     # Diseño, guion y tareas pendientes
```

El contenido narrativo es dato, no código: las cartas, personajes y finales se editan en `assets/cards/` sin modificar el motor Dart. Consulta [ORGANIZACION.md](ORGANIZACION.md) para conocer el flujo completo de una decisión y las convenciones para agregar contenido.

## Archivos de contenido principales

- `assets/cards/characters.json`: elenco, roles, biografías e imágenes.
- `assets/cards/endings.json`: condiciones y textos de los finales.
- `assets/cards/era_*.json`: cartas de cada era.
- `assets/cards/events.json`: eventos especiales.
- `assets/cards/el_creador.json`: mensajes del Creador.
- `assets/cards/campana.json`: actos de la campaña y nuevas escenas compartidas con el modo ilimitado.
- `assets/cards/arcos_narrativos.json`: agua, puerto y consecuencias cruzadas.
- `assets/cards/finales_historia.json`: cinco desenlaces políticos.

Las rutas de estos recursos están declaradas en `pubspec.yaml`. Las imágenes y los sonidos deben conservar sus rutas para que Flutter pueda empaquetarlos correctamente.

## Documentación adicional

- [docs/REVISION_Y_PROPUESTA_JUEGO.md](docs/REVISION_Y_PROPUESTA_JUEGO.md): auditoría, correcciones y propuesta narrativa priorizada.
- [docs/PROPUESTA_CARTAS_AGUA.json](docs/PROPUESTA_CARTAS_AGUA.json): muestra de tres cartas para revisar; no forma parte del mazo publicado.
- [ORGANIZACION.md](ORGANIZACION.md): arquitectura, flujo de datos y guía para escribir cartas.
- [docs/MEJORAS_PENDIENTES.md](docs/MEJORAS_PENDIENTES.md): tareas técnicas y de contenido conocidas.
- [docs/FINALES_IMAGENES.md](docs/FINALES_IMAGENES.md): especificaciones visuales de los finales.
- [docs/PERSONAJES_A_GENERAR.md](docs/PERSONAJES_A_GENERAR.md): referencias para ilustraciones de personajes.

## Licencia

El proyecto no declara todavía una licencia de distribución.

---

<p align="center">
  <sub>Desarrollado por <a href="https://andyclemente.com"><b>Andy Clemente Gago</b></a><br>
  <a href="https://andyclemente.com">andyclemente.com</a> · <a href="https://github.com/AndyCG03">GitHub</a> · <a href="https://www.linkedin.com/in/andy-clemente-gago/">LinkedIn</a></sub>
</p>
