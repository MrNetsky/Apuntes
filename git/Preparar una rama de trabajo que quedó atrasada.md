	Desde que creé rama `mejora-pagina-principal`, trabajé en otra rama (`blog/usabilidad-de-meshtastic`) y posteriormente ese trabajo fue incorporado a `main`.

Para retomar mi otra asignación, volví a la rama `mejora-pagina-principal` para continuar con mi trabajo y para ello seguí el siguiente camino:

1. **Cambiar a la rama existente:**
```bash
git switch mejora-pagina-principal
```
  
2. **Comprobar que la rama esté limpia:**
```bash
git status
```
Debe indicar que no hay nada para hacer commit y que el árbol de trabajo está limpio.

3. **Comprobar qué commits de `main` le faltan a la rama:**
```bash
git log --oneline mejora-pagina-principal..main
```
- `git log` → muestra el historial de commits.
- `--oneline` → muestra cada commit resumido en una sola línea.
- `mejora-pagina-principal..main` → Esto muestra los commits que están en `main` pero todavía no están en `mejora-pagina-principal`.
 
4. **Comprobar si la rama tiene commits propios que no están en `main`:**

```bash
git log --oneline main..mejora-pagina-principal
```
En este caso no me apareció nada, por lo que no había trabajo propio que preservar.

5. **Actualizar la rama con `main`:**    

```bash
git merge main
```
Git hizo un **Fast-forward**, llevando `mejora-pagina-principal` hasta el estado actual de `main`.