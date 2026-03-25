# Errores al interactuar con GIT

En este apartado se verán los errores comunes al interactuar con los comando y el ecosistema de GIT.

## 1. Error al sincronizar los datos de usuario:

Si al hacer `push` se te pide autenticar tus datos de GitHub, y tras introducir correctamente tus credenciales aparece el siguiente error ⚠️:

```bash
git push -u origin main
Username for 'https://github.com': user123 Password for 'https://user@github.com': ****
remote: Invalid username or token. Password authentication is not supported for Git operations. fatal: Autenticación falló para 'https://github.com/user/prueba.git/'
```

> Esto se debe a que, desde el **2021**, GitHub deshabilitó el uso de **contraseñas** para operaciones como **git push, clone, etc.**, vía **HTTPS**. Actualmente, solo acepta la autenticación de usuarios mediante:
> **SSH o Tokens de Acceso Personal (PAT)**


### 💡 Solución

Para poder autenticarnos y obtener acceso, debemos crear un token de acceso personal (PAT).

- Ve a https://github.com/settings/tokens
- Haz click en `"Generate new token (classic)"`
  ![generar token](./assets/generar-token.png)
- Dale un nombre al token y selecciona su tiempo de expiración. (ej: 30 días o "no expiration")
  ![expiración](./assets/expiracion.png)
- Marca los permisos necesarios para ese token. Para Git básico:
  - `repo` (para acceso a tus repositorios).
  - `workflow` (si vas a usar acciones de GitHub más adelante o en otros proyectos).
- Con los permisos ya seleccionados. Haz click en **"Generate token"**
- Y copia el token generado. **Ten cuidado que se muestra solo una vez**. ![token](./assets/token.png)
- La próxima vez que hagas `git push` o `git pull`, Git te pedirá:
  ```bash
  Username for 'https://github.com': tu_usuario
  Password for 'https://github.com': tu_token //pega el token generado en el anterior paso
  ```
- Para evitar que Git te pida el usuario y el token cada vez que quieras interactuar con el repositorio remoto, puedes guardar 💾 la configuración de las credenciales con:
  ```bash
  git config --global credential.helper store
  ```

## 2. Error al crear la conexión entre los repositorios:

Si es la primera vez que creamos un repositorio remoto en GitHub, al momento de realizar la conexión (`push`) del repositorio local al remoto, nos sale este error ⚠️:

```bash
git push -u origin main
error: src refspec main no concuerda con ninguno
error: falló el empuje de algunas referencias a 'https://github.com/user/prueba.git'
```

> Este error se debe a que nuestra rama actual `main` no tiene al menos un `commit`, ocasionando ese error. Entonces, porqué nos saltamos ese paso??. Nos saltamos ese paso para evitar `ensuciar` el historial de commits.

#### 💡 Solución

Para poder realizar la conexión y no ensuciar el historial de commits en el proceso. Se debe agregar un `commit vacío` que solo haga referencia a la creación o conexión/sincronización con el repo remoto:

```bash
git commit --allow-empty -m "Creación del repositorio"
```

Si unimos este nuevo paso con la configuación dada por GitHub y los pasos omitidos, los pasos para crear un repositorio sin errores es el siguiente:

```bash
git init
git commit --allow-empty -m "Creación del repositorio"
git branch -M main
git remote add origin https://github.com/user/prueba.git
git push -u origin main
```

---

## 📖 Material de Apoyo

- 📚 [Guía oficial de Git](https://git-scm.com/doc)
- 🐙 [GitHub Docs](https://docs.github.com/es)

---

## 👨‍💻 Autor - Facilitador

- [Neil Graneros Flores](https://github.com/reveluv1814)

---

🇧🇴 La Paz - Bolivia 2026
