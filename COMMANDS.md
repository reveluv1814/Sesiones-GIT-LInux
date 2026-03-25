# Comandos de Git

## 1. Comandos iniciales
```bash
git config --global user.name "Tu Nombre"
git config --global user.email "tu@email.com"
git config --list
```

## 2. Obtener un repositorio

- Clonar
    ```bash
        git clone url_repo
    ```

- Ver o configurar repositorios remotos
    ```bash
        git remote
        git remote -v # muesta la url del repositorio
        git remote add origin <url>
    ```

- Gestión de ramas
    ```bash
        git branch # lista rama actual
        git branch nombre-rama # crea rama
        git checkout nombre-rama # cambiar entre ramas
        git checkout -b nombre-rama # crear y cambiar a rama
        git switch nombre-rama
        git switch -c nombre-rama
    ```

- Estado de cambios
    ```bash
    git status
    git diff
    git log
    ```

- Preparar cambios
    ```bash    
        git add archivo.md
        git add .
    ```

- Confirmar cambios
    ```bash
        git commit -m "mensaje del commit"
    ```

- Traer cambios
    ```bash
        git pull
    ```

- Subir cambios
    ```bash
        git push
    ```