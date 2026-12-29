# Estructura / Structure

## Carpetas

| Carpeta | Normas |
|---|---|
| `ley/<año>/ley-<N>/` | Ley N (número sin puntos: `ley/2024/ley-21645/`). `ley-sn-<idNorma>/`: leyes sin número. Dos normas con el mismo número: `ley-<N>-<idNorma>/`. |
| `decreto-ley/<año>/dl-<N>/` | Decreto ley N (1973-1990); los de 1924-1932 llevan también el año en el nombre: `dl-<N>-<año>/`. |
| `dfl/<año>/dfl-<N>-<año>-<ministerio>/` | Decreto con fuerza de ley N, por año de publicación y ministerio. |
| `decreto/<organismo>/<año>/decreto-<número>/` | Decretos (supremos, reglamentarios, exentos) que publica LeyChile. |
| `resolucion/<organismo>/<año>/resolucion-<número>/` | Resoluciones (incluidas las exentas) que publica LeyChile. |

- `<organismo>`: el primer organismo (el que dicta la norma) según LeyChile, en minúsculas ASCII y sin «Ministerio de»: `hacienda`, `salud`, `transportes-y-telecomunicaciones`. Cuando el ministerio cambió de nombre se usa el nombre que LeyChile registra para la norma.
- `<año>`: en decretos y resoluciones, el año de promulgación (el año al que pertenece el número); si falta, el de publicación. En leyes, decretos ley y DFL, el año de publicación en el Diario Oficial según LeyChile; si falta, el de la primera versión.
- Antes del 2026-12-29 las leyes, decretos ley y DFL estaban en la raíz (`ley-19628/`): `data/paths.json` indica la carpeta de cada nombre antiguo, y `git log --follow` sigue el historial.
- `<número>`: tal como lo registra LeyChile, en minúsculas: `decreto-177`, `resolucion-279-exenta`, `decreto-sn`.
- Dos normas que caerían en la misma carpeta se distinguen con `-<idNorma>` (el identificador de LeyChile): `decreto/salud/2009/decreto-4-1010082/`.

Dentro de cada carpeta: `README.md` (título, fuente, fecha), `encabezado.md`, `art-NNN.md`, `art-transitorio-NNN.md`, `titulos.md`, `promulgacion.md`, según la tabla de contenidos de LeyChile.

## Commits

- Uno por versión de cada norma, fechado (mediodía, hora de Chile) por su `vigenteDesde` en LeyChile; la primera versión es `Kind: enactment`, las siguientes `Kind: amendment`.
- `Amended-by:` la norma (o normas) que LeyChile indica como origen de esa versión (Consulta/get_versiones, o las vinculaciones de modificación con la misma fecha de vigencia), con su enlace a LeyChile.
- `Kind: repeal`: la norma está derogada según LeyChile (`fecha_derogacion`); el commit, fechado ese día, elimina su carpeta. `Repealed-by:` la norma derogatoria cuando LeyChile la indica.
- Antes de 1970 git no puede guardar la fecha: el commit usa 1970-01-02 más el número de días desde 1700 (en orden); el trailer `In-force` es la fecha real.

## Recuento

`ley/`, `decreto-ley/` y `dfl/` se miden contra el universo de leyes, decretos ley y DFL; `decreto/` y `resolucion/` son una línea aparte, medida contra el catálogo de decretos y resoluciones de LeyChile. Las normas derogadas siguen contando: su texto está en la historia.

---

One folder per norm. Leyes, decretos ley and DFL under `ley/<year>/`, `decreto-ley/<year>/` and `dfl/<year>/`, by the year of publication in the Diario Oficial (before 2026-12-29 they were at the top level; `data/paths.json` maps each old name to its folder); decretos and resoluciones under `decreto/<issuing body>/<year of promulgation>/decreto-<number>/` and `resolucion/<issuing body>/<year>/resolucion-<number>/`, with `-<idNorma>` added when two norms would share a folder. One commit per version, dated by the day it took effect as LeyChile records it; `Amended-by` names the amending norm, and a `Kind: repeal` commit dated by the repeal removes a repealed norm's folder (`Repealed-by` names the repealing norm where LeyChile gives it).
