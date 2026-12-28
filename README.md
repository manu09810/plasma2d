# Plasma 2D

Motor de físicas 2D escrito en [Blood](https://blood-lang.org) puro: sin dependencias, sin C y sin permisos de sistema (`caps: []`).

## Usarlo

```sh
export PATH="$HOME/.blood/bin:$PATH"
blood run --release demo.main          # demo interactiva, vertical 9:16
blood run --release demo.main -- 4 90  # escena 4, 90 pasos adelantada
blood run --release demo.bench.main    # benchmark
blood test                             # tests
```

Arrastrá piezas con el mouse; el clic derecho explota donde apuntes. Teclas: `1` a `4` cambian de escena, espacio pausa, `R` reinicia y `E` explota en el centro de las piezas.

```rust
let w = plasma.World.new(plasma.V2.new(0.0, -10.0))
let _ = w.add_static(plasma.Shape.rect(20.0, 1.0), plasma.V2.new(0.0, -1.0), plasma.Material {})
let ball = w.add(plasma.Shape.circle(0.5), plasma.V2.new(0.0, 5.0), plasma.Material { bounce: 0.8 })
w.step(1.0 / 60.0)
```

Unidades: metros, kilos y segundos, con el eje y hacia arriba. Usá siempre un paso fijo.

## Qué tiene

- Círculos y polígonos convexos de 3 a 8 vértices, con masa e inercia calculadas.
- Fricción, rebote, y contactos especulativos para que los cuerpos rápidos no atraviesen paredes.
- Uniones: `pin` (bisagra, con `bend_hertz` para que resista doblarse), `rod` (barra), `spring` (resorte) y `rope` (soga).
- Grupos de cuerpos que no chocan entre sí, como los eslabones de una soga.
- `grab`/`drag`/`drop_grab` para el puntero, `pick` y `explode`.
- Determinista: la misma entrada da los mismos bits en el mismo binario.

## Cómo funciona

`plasma/shape.blood` tiene las formas y la colisión (ejes separadores más recorte). `plasma/world.blood` tiene el paso: sweep-and-prune, contactos que recuerdan su impulso, y 4 subpasos con restricciones blandas.

## Qué falta

- Dormir cuerpos quietos: hoy todos se calculan siempre.
- Formas cóncavas o compuestas, sensores, máscaras de colisión y raycasts.
- Varios hilos y SIMD.
- Una cadena liviana con algo muy pesado se estira: agregale una `rope`.

Blood es pre-alpha y cambia sin compatibilidad. `workspace.blood` fija la versión 0.0.25.
