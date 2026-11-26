# Documentación del Proyecto Final — PED

## Sistema de Gestión, Generación, Impresión y Corrección de Exámenes

| Campo | Detalle |
| :--- | :--- |
| **Proyecto** | Proyecto Final — PED (`proyecto final PED`) |
| **Autor** | Emiliano Lunardi |
| **Lenguaje** | C# |
| **Framework** | .NET 8.0 (`net8.0-windows`) — Windows Forms |
| **Persistencia** | Archivos de texto plano (`.txt`) |

---

## 1. Descripción General

El **Gestor de Exámenes** es una aplicación de escritorio desarrollada en **C# con Windows Forms** que permite administrar el ciclo completo de evaluación con preguntas de opción múltiple (hasta 4 opciones por pregunta):

1. **Administración del banco de preguntas** (alta, baja, modificación y filtrado por unidad).
2. **Generación automática de exámenes** a partir de una asignatura, un conjunto de unidades y una fecha, seleccionando aleatoriamente una pregunta por cada subunidad.
3. **Exportación de exámenes en formato imprimible** (`.txt`) con encabezado institucional (universidad, carrera, asignatura, fecha e identificador).
4. **Corrección interactiva de exámenes** por alumno, registrando el resultado de cada pregunta y calculando la calificación final.

---

## 2. Arquitectura del Sistema

La aplicación está organizada en tres capas lógicas dentro del espacio de nombres `proyecto_final_PED`:

- **Capa de Presentación (UI):** formularios Windows Forms (`Form1` a `Form5`) encargados de la interacción con el usuario, validaciones de entrada y visualización de datos en grillas (`DataGridView`).
- **Capa de Lógica y Persistencia (Gestores):** clases de servicio (`GestorPreguntas`, `GestorExamenes`, `GestorCorrecciones`, `Impresion`) que implementan las reglas de negocio y la lectura/escritura en archivos `.txt`.
- **Capa de Modelo (Entidades):** clases de dominio (`Pregunta`, `Examen`, `Correccion`, `ResultadoPregunta`) que representan las estructuras de datos y su serialización en registros de texto.

### Diagrama de Navegación y Flujo de Datos

```mermaid
flowchart TD
    Main["Program.Main()"] --> F1["Form1: Menú Principal"]

    F1 --> F2["Form2: Administrador de Preguntas"]
    F1 --> F3["Form3: Generador de Exámenes"]
    F1 --> F4["Form4: Generación de Archivos"]
    F1 --> F5["Form5: Corrector de Exámenes"]

    F2 --> GP["GestorPreguntas"]
    F3 --> GE["GestorExamenes"]
    F4 --> IMP["Impresion"]
    F5 --> GC["GestorCorrecciones"]
    F5 --> GP
    F5 --> GE

    GP <--> TXT1[("Preguntas.txt")]
    GE <--> TXT2[("Examenes.txt")]
    IMP --> TXT3[("Impresiones/ImpresionExamen_N.txt")]
    IMP -. lee .-> TXT1
    IMP -. lee .-> TXT2
    GC --> TXT4[("Correcciones.txt")]
```

### Estructura de Archivos del Proyecto

| Archivo | Capa | Descripción |
| :--- | :--- | :--- |
| `Program.cs` | Entrada | Punto de entrada (`Main`), inicializa la configuración de WinForms y lanza `Form1`. |
| `Form1.cs` | Presentación | Menú principal con acceso a los 4 módulos del sistema. |
| `Form2.cs` | Presentación | ABM (Alta, Baja y Modificación) de preguntas y filtrado por unidad o vista global. |
| `Form3.cs` | Presentación | Generación de exámenes seleccionando asignatura, unidades y fecha. |
| `Form4.cs` | Presentación | Selección de examen y exportación a archivo de texto listo para imprimir. |
| `Form5.cs` | Presentación | Corrección paso a paso de un examen para un alumno y cálculo de puntaje. |
| `Pregunta.cs` | Modelo | Representa una pregunta de opción múltiple, su respuesta correcta y su clasificación académica. |
| `Examen.cs` | Modelo | Representa un examen generado con su identificador, fecha, asignatura y lista de IDs de preguntas. |
| `Correcciones.cs` | Modelo | Define la clase `Correccion` con los datos del alumno, fecha, puntaje y resultados por pregunta. |
| `ResultadoPregunta.cs` | Modelo | Almacena el par `(IdPregunta, Resultado)` indicando si una respuesta fue correcta o incorrecta. |
| `GestorPreguntas.cs` | Lógica / Datos | Lectura, guardado, modificación, eliminación y búsqueda de preguntas en `Preguntas.txt`. |
| `GestorExamenes.cs` | Lógica / Datos | Algoritmo de armado aleatorio de exámenes y persistencia en `Examenes.txt`. |
| `GestorCorrecciones.cs` | Lógica / Datos | Control del recorrido de preguntas durante la corrección, verificación de respuestas y guardado en `Correcciones.txt`. |
| `Impresion.cs` | Lógica / Datos | Lectura cruzada de `Examenes.txt` y `Preguntas.txt` y escritura de archivos numerados en `Impresiones/`. |

---

## 3. Modelo de Clases

```mermaid
classDiagram
    class Pregunta {
        +Guid PreguntaId
        +string TxtPregunta
        +string Respuesta1
        +string Respuesta2
        +string Respuesta3
        +string Respuesta4
        +int RespuestaCorrecta
        +string Asignatura
        +int Unidad
        +int Subunidad
        +GenerarRegistro() string
    }

    class Examen {
        +Guid ExamenId
        +DateTime Fecha
        +string Asignatura
        +List~Guid~ IdPreguntas
        +GenerarRegistro() string
    }

    class Correccion {
        +Guid ExamenId
        +string Alumno
        +List~ResultadoPregunta~ Resultados
        +int Puntuacion
        +DateTime FechaCorreccion
        +GenerarRegistro() string
    }

    class ResultadoPregunta {
        +Guid IdPregunta
        +bool Resultado
    }

    class GestorPreguntas {
        +List~Pregunta~ Preguntas
        +GuardarPreguntas(Pregunta) void
        +GuardarTodasLasPreguntas() void
        +LeerPreguntas() List~Pregunta~
        +ModificarPregunta(Guid, Pregunta) void
        +EliminarPregunta(Guid) void
        +BuscarPreguntaPorId(Guid) Pregunta
    }

    class GestorExamenes {
        +GenerarExamen(string, List~int~, DateTime) Examen
        +LeerExamen() List~Examen~
    }

    class GestorCorrecciones {
        +List~Pregunta~ Preguntas
        +MostrarPreguntaActual() Tuple
        +VerificarRespuesta(Guid, int) bool
        +AvanzarPregunta() void
        +HayMasPreguntas() bool
        +CalcularPuntuacion() float
        +GuardarCorreccion() void
    }

    class Impresion {
        +GenerarImpresion(Guid, string, string) void
    }

    GestorPreguntas --> Pregunta : administra
    GestorExamenes --> Examen : genera y lee
    GestorExamenes --> Pregunta : selecciona
    GestorCorrecciones --> Correccion : construye
    GestorCorrecciones --> Pregunta : evalúa
    Correccion *-- ResultadoPregunta : contiene
    Impresion ..> Examen : lee
    Impresion ..> Pregunta : lee
```

### Detalle de Entidades

- **`Pregunta` (`Pregunta.cs`):** identifica cada pregunta de forma unívoca mediante un `Guid` (`PreguntaId`). Permite entre 2 y 4 opciones de respuesta (`Respuesta1` a `Respuesta4`), el índice de la opción correcta (`RespuestaCorrecta`) y su ubicación curricular (`Asignatura`, `Unidad`, `Subunidad`). Posee dos constructores: uno por parámetros y otro que reconstruye el objeto desde una línea CSV.
- **`Examen` (`Examen.cs`):** genera un `Guid` automático (`ExamenId`) y almacena `Fecha`, `Asignatura` y la lista `IdPreguntas` (`List<Guid>`) que referencia las preguntas seleccionadas.
- **`Correccion` (`Correcciones.cs`) y `ResultadoPregunta` (`ResultadoPregunta.cs`):** registran la evaluación de un alumno (`Alumno`) sobre un `ExamenId` determinado, guardando la marca temporal (`FechaCorreccion`), la puntuación y el detalle individual por cada pregunta respondida.

### Algoritmos y Reglas de Negocio Clave

1. **Generación aleatoria equitativa por subunidad (`GestorExamenes.GenerarExamen`):**
   - Recorre cada unidad solicitada por el usuario.
   - Filtra las preguntas que coinciden con la `Asignatura` y la `Unidad`.
   - Agrupa las preguntas por `Subunidad` (`GroupBy(p => p.Subunidad)`).
   - Dentro de cada subunidad, ordena aleatoriamente con `OrderBy(x => Guid.NewGuid())` y selecciona la primera pregunta (`First()`), garantizando cobertura equilibrada sin repeticiones dentro de una misma subunidad.
2. **Cálculo de calificación (`GestorCorrecciones.CalcularPuntuacion`):**
   - Calcula la nota en escala de 0 a 10 según la proporción de respuestas correctas sobre las preguntas recorridas: `(correctas / vueltas) * 10`.
3. **Generación incremental de archivos (`Impresion.ObtenerNombreArchivoUnico`):**
   - Busca secuencialmente `ImpresionExamen_1.txt`, `ImpresionExamen_2.txt`, etc., dentro del directorio `Impresiones/` para evitar sobrescribir exámenes exportados previamente.

---

## 4. Persistencia y Formato de Archivos

El sistema persiste la información en archivos de texto plano ubicados en el directorio de ejecución de la aplicación:

### 4.1. `Preguntas.txt`
Cada línea representa una pregunta separada por comas (`,`):

```text
PreguntaId,TxtPregunta,Respuesta1,Respuesta2,Respuesta3,Respuesta4,RespuestaCorrecta,Asignatura,Unidad,Subunidad
```

**Ejemplo:**
```text
d4f8a1e2-9c31-4b5e-8a10-2c3f4d5e6f70,¿Qué estructura es LIFO?,Pila,Cola,Lista,Árbol,0,PED,1,1
```

### 4.2. `Examenes.txt`
Cada línea almacena la cabecera del examen seguida de los `Guid` de sus preguntas separados por comas:

```text
ExamenId,Fecha,Asignatura,IdPregunta1,IdPregunta2,...
```

### 4.3. `Correcciones.txt`
Cada línea registra la corrección de un alumno, con la lista de resultados de preguntas separada por punto y coma (`;`):

```text
ExamenId,Alumno,FechaCorreccion,Puntuacion,IdPregunta1:True;IdPregunta2:False
```

### 4.4. `Impresiones/ImpresionExamen_N.txt`
Archivo de texto legible listo para entregar o imprimir, con el siguiente formato:

```text
=================================================
Universidad: <Universidad>
Carrera: <Carrera>
Asignatura: <Asignatura>
Fecha: <Fecha>
ID Examen: <ExamenId>
=================================================

Pregunta 1: <Texto de la pregunta>
  a) <Respuesta 1>
  b) <Respuesta 2>
  c) <Respuesta 3>
  d) <Respuesta 4>

=================================================
Fin del examen.
```

*(Las opciones `c)` y `d)` se omiten automáticamente si fueron dejadas en blanco).*

---

## 5. Manual de Uso por Módulo

### Menú Principal (`Form1`)
Al iniciar la aplicación se muestra el menú con cuatro accesos:
- **Administrador de Preguntas** → abre `Form2`.
- **Generador de exámenes** → abre `Form3`.
- **Generación de Archivos "examen"** → abre `Form4`.
- **Corrector de exámenes** → abre `Form5`.

### Módulo 1: Administrador de Preguntas (`Form2`)
- **Crear pregunta:** completar el enunciado, al menos las respuestas 1 y 2 (no pueden ser iguales entre sí), indicar la respuesta correcta (1 a 4), la asignatura, la unidad y la subunidad, y presionar **Crear pregunta**.
- **Modificar pregunta:** seleccionar una fila en la grilla, completar los nuevos valores en los campos y presionar **Modificar Pregunta** (solicita confirmación).
- **Borrar pregunta:** seleccionar una fila en la grilla y presionar **Borrar pregunta** (solicita confirmación).
- **Filtrado:** usar **Por Unidad** para visualizar solo las preguntas de la unidad indicada en el selector numérico, o **Por Global** para volver a listar todas las preguntas.

### Módulo 2: Generador de Exámenes (`Form3`)
1. Ingresar el nombre de la **Asignatura a evaluar**.
2. Ingresar las unidades deseadas separadas por barra `/`, en formato `N/N/N` (por ejemplo: `1/2/3`).
3. Seleccionar la **Fecha de examen** en el calendario.
4. Presionar **Generar examen**. El sistema crea el examen, lo guarda en `Examenes.txt` y muestra el ID generado.

### Módulo 3: Generación de Archivos de Impresión (`Form4`)
1. Ingresar los **Datos de la Universidad** y la **Carrera**.
2. Seleccionar un examen de la tabla.
3. Presionar **Generar Impresion** para exportar el archivo en `Impresiones/ImpresionExamen_N.txt`.

### Módulo 4: Corrector de Exámenes (`Form5`)
1. Seleccionar un examen de la grilla y completar el campo **Nombre y Apellido** del alumno.
2. Presionar **Seleccionar** para habilitar el panel de corrección.
3. Para cada pregunta mostrada, ingresar el número de respuesta del alumno y presionar **Siguiente** (el sistema informa si fue correcta o incorrecta y avanza a la siguiente).
4. Al concluir o presionar **Finalizar**, se muestra la calificación final y se guarda el registro en `Correcciones.txt`.

---

## 6. Requisitos y Ejecución

### Requisitos
- Sistema operativo **Windows**.
- **.NET 8.0 SDK** (o superior) o **Visual Studio 2022** con la carga de trabajo *Desarrollo de escritorio de .NET*.

### Compilación y Ejecución
- **Desde Visual Studio:** abrir `proyecto final PED.sln` y presionar `F5` (o `Ctrl+Shift+B` para compilar).
- **Desde consola (PowerShell / CMD):**
  ```powershell
  dotnet build "proyecto final PED.csproj"
  dotnet run --project "proyecto final PED.csproj"
  ```
