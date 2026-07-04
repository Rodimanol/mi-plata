# Mi Plata v1.1 — PWA instalable

Presupuesto por sobres. Carpeta autónoma: sin compilar, funciona sin señal
tras la primera carga. Los datos viven en el teléfono (localStorage) —
seguí exportando respaldos desde Sobres → «Exportar respaldo».

## Qué se corrigió respecto a tu versión (v1.1)

1. La tarjeta de Ahorro decía «Guardado Bs 20 de Bs 100» cuando en
   realidad tenías Bs 80 guardados (mostraba lo retirado, no lo guardado).
2. En el reparto, un monto negativo creaba plata de la nada
   (entraban Bs 100 y podías asignar Bs 150). Ya no acepta negativos.
3. Un nombre de sobre o nota con `<` o comillas rompía/inyectaba la
   pantalla. Ahora todo texto va escapado.
Además: manifest e íconos reales (el manifest embebido en data-URI no
dispara «Instalar aplicación» en Chrome Android) y service worker offline.

Tus respaldos anteriores siguen siendo 100% compatibles.

## Publicar en GitHub Pages

1. En github.com crea un repositorio nuevo, p. ej. `mi-plata` (público).
2. Sube TODOS los archivos de esta carpeta (sueltos, en la raíz del repo):
   Add file → Upload files → arrastra → Commit changes.
3. Settings → Pages → Source: «Deploy from a branch» → `main`, `/ (root)` → Save.
4. En 1–2 min queda en: `https://TU-USUARIO.github.io/mi-plata/`

## Instalar en Android

Chrome del teléfono → abrir la URL → menú ⋮ → «Instalar aplicación».
Primera vez con la app instalada: Sobres → «Importar respaldo» y elegí
tu último .json para traer tus datos.

## Actualizar más adelante

Reemplazá archivos en el repo y subí la versión en `sw.js`
(`miplata-v1.1.0` → `v1.1.1`) para que el teléfono tome lo nuevo. 
