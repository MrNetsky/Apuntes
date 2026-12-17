### Situación inicial

Estaba trabajando en:

```
mejora-pagina-principal
```

Tenía trabajo **sin commit**:

```
src/pages/index.tsx
src/pages/index.module.css
static/img/Logo-Color-Claro.png
static/img/nande-hero.png
```

Necesitaba cambiar temporalmente de tarea para actualizar un PDF.

---

## 1. Guardar temporalmente el trabajo

```
git stash -u
```

- `git stash` → guarda temporalmente cambios sin commit.
- `-u` (`--include-untracked`) → también guarda archivos nuevos que Git todavía no está siguiendo.

Esto permitió dejar el árbol de trabajo limpio sin hacer un commit incompleto.

---

## 2. Cambiar a `main`

```
git switch main
```

Se comprobó con:

```
git status
```

que `main` estaba limpio.

Como `main` tenía un commit local que todavía no estaba en el fork:

```
git push
```

Esto sincronizó:

```
main local → origin/main
```

---

## 3. Crear una rama para la tarea del PDF

Se creó y se cambió a:

```
git switch -c docs/actualizar-guia-meshtastic
```

En esta rama se reemplazó el PDF manteniendo **exactamente el mismo nombre y ubicación** para no romper los enlaces existentes:

```
static/pdf/guia-meshtastic-combate-contra-el-fuego.pdf
```

Se utilizó:

```
cp "$HOME/Descargas/Guía de Meshtastic para el combate contra el fuego.pdf" \
"static/pdf/guia-meshtastic-combate-contra-el-fuego.pdf"
```

Después se probó Docusaurus y se comprobó que el PDF era el correcto.

---

## 4. Commit y push

```
git add "static/pdf/guia-meshtastic-combate-contra-el-fuego.pdf"
```

Luego:

```
git commit -m "Actualización de la guía: Cargar mapas .kml y .kmz"
```

Y como era una rama nueva:

```
git push --set-upstream origin docs/actualizar-guia-meshtastic
```

GitHub advirtió que el PDF pesaba **56,13 MB**, superando los 50 MB recomendados, pero aceptó el archivo.

---

## 5. Corregir la rama antes del PR

Al intentar crear el PR descubrimos que la rama incluía también un commit de estética que **no debía formar parte del PR**.

Historial incorrecto:

```
upstream/main
   ↓
commit de estética ❌
   ↓
commit del PDF ✅
```

Se reorganizó la rama con:

```
git rebase --onto upstream/main 93592ab docs/actualizar-guia-meshtastic
```

Esto dejó:

```
upstream/main
   ↓
commit del PDF ✅
```

Como el historial remoto había cambiado, se actualizó el fork mediante:

```
git push --force-with-lease
```

`--force-with-lease` se utilizó porque habíamos reescrito el historial, pero de forma más segura que `--force`.

Después se comprobó en GitHub que el PR contenía:

```
1 commit
1 archivo cambiado
```

y solamente el PDF.

El PR fue creado y **mergeado**.

---

## 6. Eliminar la rama del PDF

Primero se volvió a `main`:

```
git switch main
```

Se eliminó la rama local:

```
git branch -d docs/actualizar-guia-meshtastic
```

Y después la rama del fork:

```
git push origin --delete docs/actualizar-guia-meshtastic
```

El commit no se perdió: ya estaba incorporado mediante el PR.

---

## 7. Actualizar `main` desde el repositorio original

Primero:

```
git fetch upstream
```

Esto actualizó la referencia:

```
upstream/main
```

Luego:

```
git merge upstream/main
```

Git creó un **merge commit**, incorporando los cambios nuevos del repositorio original. SIEMPRE se abre un editor de texto de la terminal, sino se abre, corrobora porque es probable que el `git fetch upstream` haya fallado.

Después se comprobó:

```
git status
```

y el árbol estaba limpio.

Finalmente:

```
git push
```

Esto sincronizó:

```
main local → origin/main
```

---

## 8. Volver a la rama de estética

```
git switch mejora-pagina-principal
```

Y se recuperó el trabajo guardado:

```
git stash pop
```

Esto volvió a colocar:

```
src/pages/index.tsx
src/pages/index.module.css
static/img/Logo-Color-Claro.png
static/img/nande-hero.png
```

Finalmente:

```
git status
```

confirmó que los cuatro cambios seguían presentes.

---

# Resultado final

Terminamos nuevamente en:

```
mejora-pagina-principal
```

con el trabajo de estética intacto y listo para continuar.