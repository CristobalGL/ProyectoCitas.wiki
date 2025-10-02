**Configuración**
1. Clonar el repositorio:
git clone https://github.com/CristobalGL/ProyectoCitas.git
cd ProyectoCitas
2. Abrir el proyecto en IntelliJ IDEA o cualquier IDE Java.
3. Verificar que la carpeta db/ exista (si está vacía, el programa la llenará automáticamente).

**Ejecución**
Para ejecutar directamente desde IntelliJ IDEA:
1. Abrir la clase Main.
2. Ejecutar el método main().

**Generar FAT JAR ejecutable**
Opción 1: Usando IntelliJ IDEA
1. Ir a File > Project Structure > Artifacts.
2. Click en + > JAR > From modules with dependencies.
3. Seleccionar la clase Main.
4. En Build > Build Artifacts > Build.
5. El archivo .jar se generará en la carpeta out/artifacts/.


**Ejecutar el JAR:**
1. Ubicar la ruta del JAR desde la terminal Git BASH
2. Ejecutar el comando <java -jar ProyectoCitas.jar>
