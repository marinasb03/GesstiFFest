# 🎵 GesstiFFest - Prototipo de Gestión de Festivales de Música

### 📅 Interacción Persona-Ordenador I (IPO-I)  
**Grado en Ingeniería Informática (Curso 2024/2025)**  
Proyecto realizado por:
- Marina Sobrino
- Santiago Sánchez-Celemín  
- Inés de la Granja

---

## 📌 Descripción del proyecto

**GesstiFFest** es un prototipo de escritorio diseñado con **WPF (Windows Presentation Foundation)** para la gestión de festivales de música. El objetivo de este proyecto es aplicar conceptos de usabilidad, diseño de interfaces y factores humanos estudiados en la asignatura.

Este prototipo permite gestionar festivales, artistas, escenarios (opcional) y usuarios con acceso autenticado, proporcionando un entorno visual intuitivo y funcional.

---

## 🎯 Objetivos de la práctica

- Practicar el diseño de interfaces gráficas de escritorio.
- Emplear principios de usabilidad (retroalimentación, consistencia, prevención de errores, etc.).
- Implementar un prototipo funcional en **C# / WPF**, simulando gestión de datos sin necesidad de persistencia real.
- Incluir elementos de ayuda, autenticación y navegación básica.

---

## 🧩 Funcionalidades

### 🗂 Gestión de festivales:
- Nombre, fechas, lugar, cartel, precios, redes sociales...
- Estado del festival (planificado, pasado, cancelado...).
- Información adicional (vídeos, patrocinadores, normas, etc.)

### 🎤 Gestión de artistas:
- Datos personales y profesionales del artista o grupo.
- Imagen, género, biografía, caché.
- Fecha y lugar de actuación.

### 🎪 Gestión de escenarios (opcional, para grupos de 3):
- Ubicación, aforo, servicios, planos.
- Cronograma de actuaciones por día y hora.

### 🔐 Acceso:
- Ventana de login con usuario y clave.
- Pantalla de inicio con la foto y último acceso del usuario.

### 🛠 Cobertura funcional:
- Crear, modificar, eliminar y consultar datos.
- Navegación entre ventanas.
- Mensajes de error, confirmación y ayuda contextual.

---

## 🗂 Estructura del proyecto
```plaintext
GesstiFFest/
|   GesstiFFest.sln
|   GesstiFFest.slnLaunch
|   
+---.vs
|   |   slnx.sqlite
|   |   VSWorkspaceState.json
|   |   
|   \---GesstiFFest
|       +---FileContentIndex
|       |       01692004-3ca8-4566-b349-acdbb5e49e5b.vsidx
|       |       024c9310-939e-4ea1-9ba8-e5c1b3cac236.vsidx
|       |       ...
|       |
|       \---v17
|           |   .suo
|           |   DocumentLayout.backup.json
|           |   DocumentLayout.json
|           |
|           \---TestStore
|               \---0
|                       000.testlog
|                       testlog.manifest
|
\---GesstiFFest
    |   AddArtista.xaml
    |   AddArtista.xaml.cs
    |   AddFestival.xaml
    |   AddFestival.xaml.cs
    |   App.config
    |   App.xaml
    |   App.xaml.cs
    |   Calendario.xaml
    |   Calendario.xaml.cs
    |   DatosFestivales.txt
    |   Editar.png
    |   GesstiFFest.csproj
    |   GesstiFFest.csproj.user
    |   GestionFestivalesxaml.xaml
    |   GestionFestivalesxaml.xaml.cs
    |   ...
    |
    +---.vs
    +---bin
    |   +---Debug
    |   |   |   DatosArtistas.XML
    |   |   |   DatosFestivales.XML
    |   |   |   GesstiFFest.exe
    |   |   |   usuarios.XML
    |   |   |
    |   |   +---Fotos
    |   |   |       Bandera_de_España.svg
    |   |   |       España.jpg
    |   |   |       Logo IPO.png
    |   |   |
    |   |   +---Fotos Artistas
    |   |   |       Aitana.jpg
    |   |   |       BillieEilish.jpg
    |   |   |       PostMalone.jpg
    |   |   |
    |   |   +---FotosEscenarios
    |   |   |       PlanoDanceStage.png
    |   |   |       PlanoMainStage.png
    |   |   |       PlanoSunsetStage.png
    |   |   |
    |   |   +---FotosFestivales
    |   |   |       MedusaFest2024.jpg
    |   |   |       primaverafest.jpg
    |   |   |       Zevra2025.jpg
    |   |   |
    |   |   +---FotosParticipantes
    |   |   |       foto_ines.jpg
    |   |   |       foto_marina.jpg
    |   |   |
    |   |   \---IconosRedSocial
    |   |           Facebook.png
    |   |           Insta.jpg
    |   |           X.jpg
    |   |
    |   \---Release
    |
    +---Fotos
    |       Bandera_de_España.svg
    |       imagen_registro.png
    |
    +---Fotos Artistas
    |       PostMalone.jpg
    |
    +---FotosEscenarios
    |       PlanoDanceStage.png
    |       PlanoMainStage.png
    |
    +---FotosFestivales
    |       Electronic.jpg
    |       PS2025.jpg
    |       WF2025.jpeg
    |
    +---FotosParticipantes
    |       foto_ines.jpg
    |       foto_marina.jpg
    |
    +---IconosRedSocial
    |       Facebook.png
    |       Insta.jpg
    |
    +---obj
    |   +---Debug
    |   |   |   AddArtista.baml
    |   |   |   AddFestival.g.cs
    |   |   |   GesstiFFest.exe
    |   |   |   Gestion_Artistas.g.cs
    |   |   |   Gestion_Festivales.g.cs
    |   |   |   Login_correcto.g.cs
    |   |   |   MainWindow.g.cs
    |   |   |
    |   |   \---TempPE
    |   |           TextTemplate1.cs.dll
    |   |
    |   \---Release
    |           Escenarios.baml
    |           GestionUsuarios.g.cs
    |           MainWindow.baml
    |
    \---Properties
            AssemblyInfo.cs
            Resources.resx
            Settings.settings

