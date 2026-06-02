# 💻 Guía de Instalación — Visual Studio Code
### El editor de código más popular del mundo

---

**Autor:** Ramón  
**Versión:** 1.0  
**Fecha:** Junio 2026  
**Asignatura:** Tecnologías de la Información  

---

## 📋 Índice

1. [¿Qué es Visual Studio Code?](#qué-es-visual-studio-code)
2. [Requisitos del sistema](#requisitos-del-sistema)
3. [Descarga del instalador](#descarga-del-instalador)
4. [Instalación en Windows](#instalación-en-windows)
5. [Instalación en macOS](#instalación-en-macos)
6. [Instalación en Linux](#instalación-en-linux)
7. [Configuración inicial](#configuración-inicial)
8. [Extensiones recomendadas](#extensiones-recomendadas)
9. [Tabla comparativa de editores](#tabla-comparativa-de-editores)
10. [Recursos adicionales](#recursos-adicionales)
11. [Conclusiones](#conclusiones)

---

## 1. ¿Qué es Visual Studio Code?

**Visual Studio Code** (VS Code) es un editor de código fuente gratuito, de código abierto y multiplataforma desarrollado por **Microsoft**. Desde su lanzamiento en 2015, se ha convertido en el editor más utilizado por desarrolladores en todo el mundo gracias a su velocidad, flexibilidad y ecosistema de extensiones.

Entre sus características más destacadas se encuentran:

- Resaltado de sintaxis para más de 50 lenguajes de programación
- Autocompletado de código inteligente (IntelliSense)
- Depurador integrado
- Control de versiones con Git incorporado
- Terminal integrada
- Más de 30,000 extensiones disponibles en el Marketplace

> 💡 Según la encuesta de Stack Overflow 2024, VS Code es el entorno de desarrollo más popular con más del **73%** de preferencia entre desarrolladores profesionales.

---

## 2. Requisitos del sistema

Antes de instalar VS Code, verifica que tu equipo cumpla con los requisitos mínimos:

### Requisitos mínimos

- **Procesador:** 1.6 GHz o superior
- **RAM:** 1 GB (se recomiendan 4 GB o más)
- **Espacio en disco:** 500 MB disponibles
- **Resolución de pantalla:** 1024 × 768

### Sistemas operativos compatibles

- **Windows:** 10 y 11 (64 bits)
- **macOS:** 10.15 Catalina o superior
- **Linux:** Ubuntu 18.04+, Debian 10+, Fedora 36+, entre otras distribuciones

---

## 3. Descarga del instalador

El instalador oficial se descarga desde el sitio web de VS Code:

🌐 **[code.visualstudio.com](https://code.visualstudio.com)**

![Página oficial de descarga de VS Code](https://code.visualstudio.com/opengraphimg/opengraph-home.png)

En la página principal, el sitio detecta automáticamente tu sistema operativo y muestra el botón de descarga correspondiente. También puedes seleccionar manualmente tu plataforma desde la sección **"Other downloads"**.

---

## 4. Instalación en Windows

Sigue estos pasos para instalar VS Code en Windows:

1. Descarga el archivo `VSCodeSetup-x64-*.exe` desde el sitio oficial
2. Ejecuta el instalador haciendo doble clic sobre él
3. Acepta el **Acuerdo de Licencia** y haz clic en *Siguiente*
4. Elige la carpeta de destino (se recomienda dejar la predeterminada)
5. En la pantalla de **Tareas adicionales**, marca las siguientes opciones:
   - ✅ Agregar al PATH
   - ✅ Registrar VS Code como editor predeterminado
   - ✅ Agregar acción "Abrir con Code" al menú contextual
6. Haz clic en *Instalar* y espera a que finalice el proceso
7. Haz clic en *Finalizar* para abrir VS Code

### Verificar la instalación desde la terminal

```bash
# Verifica que VS Code esté correctamente en el PATH
code --version

# Resultado esperado (ejemplo):
# 1.89.1
# b58957e67ee1e712cebf466b995adf4c5307b2bd
# x64
```

---

## 5. Instalación en macOS

### Método 1 — Descarga directa

1. Descarga el archivo `.zip` desde [code.visualstudio.com](https://code.visualstudio.com)
2. Abre el `.zip`; se extraerá la aplicación `Visual Studio Code.app`
3. Arrastra `Visual Studio Code.app` a la carpeta **Aplicaciones**
4. Abre VS Code desde el Launchpad o Spotlight

### Método 2 — Usando Homebrew (recomendado)

```bash
# Instala Homebrew si aún no lo tienes
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# Instala VS Code con Homebrew Cask
brew install --cask visual-studio-code

# Verifica la instalación
code --version
```

### Agregar `code` al PATH en macOS

1. Abre VS Code
2. Presiona `Cmd + Shift + P` para abrir la paleta de comandos
3. Escribe: `Shell Command: Install 'code' command in PATH`
4. Presiona `Enter`

---

## 6. Instalación en Linux

### Ubuntu y Debian (usando .deb)

```bash
# Descarga el paquete .deb
wget -O vscode.deb "https://code.visualstudio.com/sha/download?build=stable&os=linux-deb-x64"

# Instala el paquete
sudo apt install ./vscode.deb

# Abre VS Code
code
```

### Usando Snap (universal para la mayoría de distros)

```bash
# Instala VS Code desde Snap Store
sudo snap install code --classic

# Verifica la instalación
code --version
```

### Fedora / RHEL / openSUSE (usando .rpm)

```bash
# Importa la clave GPG de Microsoft
sudo rpm --import https://packages.microsoft.com/keys/microsoft.asc

# Instala el paquete .rpm
sudo dnf install code
```

---

## 7. Configuración inicial

Al abrir VS Code por primera vez, se recomienda realizar la siguiente configuración básica:

### 7.1 Seleccionar el tema de color

1. Presiona `Ctrl + Shift + P` (o `Cmd + Shift + P` en Mac)
2. Escribe: `Color Theme`
3. Elige entre los temas disponibles:
   - **Dark+** (predeterminado oscuro)
   - **Light+** (predeterminado claro)
   - **One Dark Pro** (requiere extensión)

### 7.2 Configurar el autoguardado

```json
// settings.json — Configuración recomendada para principiantes
{
  "editor.fontSize": 14,
  "editor.tabSize": 2,
  "editor.formatOnSave": true,
  "files.autoSave": "afterDelay",
  "files.autoSaveDelay": 1000,
  "editor.wordWrap": "on",
  "terminal.integrated.defaultProfile.windows": "Git Bash"
}
```

Para editar este archivo: `Ctrl + Shift + P` → `Open User Settings (JSON)`

---

## 8. Extensiones recomendadas

Las extensiones amplían las funcionalidades de VS Code. Para instalarlas, ve a la pestaña de **Extensiones** (`Ctrl + Shift + X`) y busca por nombre.

### Extensiones esenciales

- **Prettier — Code formatter:** Formatea automáticamente el código al guardar
- **ESLint:** Detecta errores de JavaScript/TypeScript en tiempo real
- **GitLens:** Mejora la integración con Git mostrando el historial por línea
- **Live Server:** Lanza un servidor local con recarga automática para HTML/CSS
- **Path IntelliSense:** Autocompletado de rutas de archivos

### Extensiones por lenguaje

- **C# Dev Kit** — Para proyectos en C# y .NET
- **Python** — Soporte completo para Python (depuración, linting, Jupyter)
- **Bracket Pair Colorizer** — Colorea los pares de corchetes y llaves
- **Thunder Client** — Cliente REST API integrado en VS Code

### Instalar extensiones desde la terminal

```bash
# Instala una extensión directamente desde la línea de comandos
code --install-extension esbenp.prettier-vscode
code --install-extension ms-vscode.csharp
code --install-extension eamodio.gitlens

# Lista todas las extensiones instaladas
code --list-extensions
```

---

## 9. Tabla comparativa de editores

| Característica | VS Code | Sublime Text | Notepad++ | Vim |
|---|---|---|---|---|
| Precio | Gratuito | $99 (licencia) | Gratuito | Gratuito |
| Multiplataforma | ✅ Sí | ✅ Sí | ❌ Solo Windows | ✅ Sí |
| Extensiones | +30,000 | +5,000 | +200 | +1,000 |
| Depurador integrado | ✅ Sí | ❌ No | ❌ No | ⚠️ Plugin |
| Git integrado | ✅ Sí | ⚠️ Plugin | ❌ No | ⚠️ Plugin |
| Curva de aprendizaje | Baja | Baja | Muy baja | Alta |
| Rendimiento | Alto | Muy alto | Muy alto | Excelente |

---

## 10. Recursos adicionales

Para aprender más sobre VS Code y sacarle el máximo provecho:

- 📘 **Documentación oficial:** [code.visualstudio.com/docs](https://code.visualstudio.com/docs)
- 🎥 **Videos introductorios de Microsoft:** [aka.ms/vscode-videos](https://aka.ms/vscode-videos)
- 🧩 **Marketplace de extensiones:** [marketplace.visualstudio.com](https://marketplace.visualstudio.com/vscode)
- ⌨️ **Hoja de atajos de teclado (Windows):** [Descargar PDF](https://code.visualstudio.com/shortcuts/keyboard-shortcuts-windows.pdf)
- 💬 **Comunidad en GitHub:** [github.com/microsoft/vscode](https://github.com/microsoft/vscode)

---

## 11. Conclusiones

A lo largo de esta guía se explicó paso a paso el proceso completo de instalación y configuración inicial de **Visual Studio Code** en los tres sistemas operativos más utilizados: Windows, macOS y Linux.

Los puntos clave aprendidos son:

- VS Code es una herramienta **gratuita, multiplataforma y extensible** adecuada para cualquier lenguaje de programación
- La instalación es sencilla en todos los sistemas operativos, con opciones tanto gráficas como desde la terminal
- La **configuración inicial** y la instalación de extensiones marcan una gran diferencia en la productividad diaria
- Existe una **comunidad activa** y abundante documentación oficial que facilita el aprendizaje continuo

Instalar y dominar un buen editor de código es uno de los primeros pasos para cualquier desarrollador. VS Code, por su equilibrio entre simplicidad y potencia, es la elección ideal tanto para principiantes como para profesionales.

> *"Un buen entorno de desarrollo no hace el código por ti, pero sí hace que programar sea un placer."*

---

*Documentación elaborada para la asignatura de Tecnologías de la Información — Junio 2026*
