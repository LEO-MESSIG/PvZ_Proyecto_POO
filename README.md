# Plantas vs Zombies — Proyecto ordinario final

Proyecto final de **Programación Orientada a Objetos**, Universidad Anáhuac Mayab.
Versión de *Plantas vs Zombies* escrita en Java 21 con Swing, sin librerías externas.

**Equipo:** Marisol Delgado Santiago · Leonel Mesino Galeana · Demian Bogarin · Christopher Herrera
**Profesora:** Lizbeth Hernández Olan
**Video de presentación:** https://youtu.be/66nsEHASqOM

## Documentación

- [`docs/Documentacion_PvZ.pdf`](docs/Documentacion_PvZ.pdf): documento completo del proyecto (descripción, conceptos de POO, capturas y conclusiones).
- [`docs/Diagrama_UML_PvZ.pdf`](docs/Diagrama_UML_PvZ.pdf): diagrama de clases UML completo.

## Cómo ejecutarlo

1. Descarga o clona el repositorio.
2. En Apache NetBeans: **File → Open Project** y selecciona la carpeta del proyecto (la que contiene `build.xml`).
3. Ejecuta con **Run Project (F6)**. Requiere JDK 21.

## Cómo jugar

- **Start Adventure** o Enter para empezar.
- Coloca plantas con el mouse o con las teclas 1 (Lanzaguisantes), 2 (Girasol), 3 (Nuez) y 4 (Mina).
- Haz clic en los soles para recogerlos. La pala (tecla 5) quita plantas.
- P pausa, M silencia y Esc cancela la selección.
- Sobrevive a las tres oleadas (11, 15 y 19 zombies).

## Estructura del proyecto

```
src/
├── PvZ/            Código fuente (25 clases e interfaces)
├── Sprites/        Imágenes del juego
│   ├── Modern/     Animaciones de plantas y zombies
│   ├── Menu/       Menú principal
│   ├── UI/         Barra de semillas, avisos, pantalla de victoria
│   ├── Pausa/      Menú de pausa
│   ├── Intro/      Letras "Ready, Set, Plant!"
│   ├── plantas/    Íconos de plantas y guisante
│   └── herramientas/
└── Audio/          Música y efectos de sonido (.wav)
docs/               Documentación y diagrama UML
nbproject/          Configuración de NetBeans
```

## Dónde ver cada concepto de POO

| Concepto | Clases |
| --- | --- |
| Abstracción | `Entidad`, `Planta`, `Zombie` (clases abstractas) |
| Encapsulamiento | `Entidad` (atributos privados, `getVida()`, `recibirDanio()`) |
| Herencia | `Girasol`, `Lanzaguisantes`, `Nuez`, `Mina` → `Planta`; `ZombieNormal`, `ZombieCono`, `ZombieBalde`, `ZombieBandera` → `Zombie` |
| Polimorfismo | `Juego.actualizar()` recorre el tablero y la lista de zombies |
| Interfaces | `Actualizable`, `Dibujable` (implementadas por `Entidad`, `Sol`, `Podadora`) |
| Sobrecarga | `Animacion.dibujar(...)` (tres versiones) |
| Composición | `Juego` contiene tablero, zombies, soles, podadoras, pala y audio |

Todas las clases tienen comentarios en español que explican su función.

---
Los gráficos y sonidos se basan en el juego original *Plants vs. Zombies* y se usan solo con fines educativos.
