**Clases del sistema**

**1. Clase Doctor**
Propósito: Representa a un doctor en el sistema.
Variables:
id (String): Identificador único.
nombre (String): Nombre completo.
especialidad (String): Especialidad médica.
Métodos:
Constructor con parámetros.
Getters y Setters.
toString() para mostrar información.

**2. Clase Paciente**
Propósito: Representa a un paciente.
Variables:
id (String): Identificador único.
nombre (String): Nombre completo.
edad (int): Edad del paciente.
Métodos:
Constructor con parámetros.
Getters y Setters.
toString().

**3. Clase Cita**
Propósito: Representa una cita médica.
Variables:
doctor (Doctor): Doctor asignado.
paciente (Paciente): Paciente de la cita.
fecha (String): Fecha de la cita.
hora (String): Hora de la cita.
Métodos:
Constructor con parámetros.
Getters y Setters.
toString().

**4. Clase GestorCitas**
Propósito: Administrar doctores, pacientes y citas.
Variables:
Listas de doctores, pacientes y citas.
Métodos:
agregarDoctor().
agregarPaciente().
agendarCita().
listarCitas().
Métodos de carga/guardado en archivos dentro de db/.
Validación y regeneración de archivos faltantes.

**5. Clase Main**
Propósito: Clase principal con el menú de ejecución.
Métodos:
main(String[] args): Punto de entrada de la aplicación.
Muestra opciones de menú para interactuar con el usuario.

**Diagrama de Flujo Inicial**
<img width="1098" height="1091" alt="image" src="https://github.com/user-attachments/assets/2ad0eee0-e335-4ae4-87ee-b1748e522c87" />
