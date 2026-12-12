# Publicar la política de privacidad en GitHub Pages

> **Estado: publicada.** Página activa en
> <https://zellvengeance-ux.github.io/karaoky-live/> (repo
> <https://github.com/zellvengeance-ux/karaoky-live>, rama `main`, carpeta raíz).
> Para actualizarla: edita `index.html`, `git add -A`, `git commit -m "…"` y `git push`.

La Microsoft Store exige una **URL pública** para la política de privacidad. Esta carpeta tiene la
página lista (`index.html`, con la política en español e inglés) para subirla a tu cuenta
<https://github.com/zellvengeance-ux>.

## Opción A — repo dedicado (recomendado)

1. Crea un repositorio **público** llamado `karaoky-live` en https://github.com/new
   (sin README, sin .gitignore).
2. Esta carpeta ya es un repo git con un commit. Solo falta enlazarlo y subirlo:

   ```bash
   cd publicar-github
   git remote add origin https://github.com/zellvengeance-ux/karaoky-live.git
   git push -u origin main
   ```

   (Si pide credenciales, usa tu cuenta de GitHub o un token con permiso `repo`.)

3. En el repo: **Settings → Pages → Source: Deploy from a branch → Branch: main / (root) → Save**.
4. En uno o dos minutos queda en:

   ```
   https://zellvengeance-ux.github.io/karaoky-live/
   ```

5. Pon esa URL en la ficha de la Store y en `Programa.Privacidad` (`nativo\Programa.cs`).

## Opción B — carpeta `docs` de otro repo

Si prefieres usar un repo existente (por ejemplo el del portafolio):

1. Crea la carpeta `docs/` y copia `index.html` e `icono.png` ahí.
2. **Settings → Pages → Branch: main / docs**.
3. La URL sería `https://zellvengeance-ux.github.io/<repo>/`.

## Verificación

- Abre la URL en el navegador: debe verse la página oscura con el logo, la sección en español y la
  sección en inglés.
- Prueba el enlace `mailto:` y el enlace al portafolio
  (<https://github.com/zellvengeance-ux>).
- Desde la app: **Acerca de → Política de privacidad** debe abrir esa URL (usa
  `Programa.AbrirPrivacidad`, que respeta `Programa.Privacidad`).

## Notas

- El texto completo en Markdown está en `legal\PRIVACIDAD.md` (ES/EN); esta página es la versión
  publicable.
- Si cambias la política, actualiza **los dos** documentos y la fecha.
- No pongas datos personales en el repo: solo la política y el logo.
