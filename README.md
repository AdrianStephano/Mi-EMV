# Entorno de Desarrollo: Web API .NET 8 & SQL Server

Este repositorio contiene la configuración necesaria para desplegar un **Entorno Mínimo Viable (EMV)** de desarrollo basado en contenedores, garantizando paridad entre entornos y una configuración rápida.

## 1. Descripción
Entorno de desarrollo preconfigurado para el desarrollo de Web APIs utilizando:
* **C# .NET 8.0 SDK** (Servicio `dotnet-app`)
* **SQL Server 2022** (Servicio `sql-db`)

## 2. Requisitos Previos
* **Docker** y **Docker Compose**.
* **Visual Studio Code**.
* Extensión **Dev Containers** de VS Code.

## 3. Configuración Inicial (Dev Containers)
Al abrir esta carpeta con VS Code, el editor detectará el archivo `.devcontainer/devcontainer.json`.

1. Haga clic en el botón azul en la esquina inferior izquierda o use la paleta de comandos (`F1`) y seleccione **Dev Containers: Reopen in Container**.
2. VS Code levantará los servicios definidos en el `docker-compose.yml`.
3. **Extensiones automáticas:** El entorno instalará automáticamente:
    * `ms-dotnettools.csdevkit` (C# Dev Kit).
    * `ms-vscode.cpptools` (C++ Tools).
    * `ms-mssql.mssql` (SQL Server extension para VS Code).

## 4. Conexión a la Base de Datos
Para configurar la cadena de conexión en su aplicación o conectarse mediante la extensión de VS Code:

* **Host:** `sql-db`
* **Puerto:** `1433`
* **Usuario:** `sa`
* **Password:** (La contraseña segura configurada en el archivo docker-compose.yml)

Gracias a la extensión `mssql` instalada, puede gestionar tablas y ejecutar queries directamente desde el panel lateral de **SQL Server** en VS Code.

## 5. Validación del Entorno
Para verificar que el SDK de .NET está listo, abra una terminal integrada en VS Code y ejecute:
```bash
dotnet --version
```

## 6. Persistencia y Apagado

### Persistencia de Datos
Los datos de SQL Server se almacenan de forma persistente en el volumen de Docker llamado `mssql-data` (mapeado internamente a `/var/opt/mssql`). Esto garantiza que todas las bases de datos, tablas y registros creados se mantengan intactos incluso si los contenedores se detienen o se eliminan.

### Gestión de Recursos y Apagado
El entorno está configurado con la instrucción `"shutdownAction": "none"` en el archivo `devcontainer.json`. Esto significa que al cerrar Visual Studio Code, los contenedores seguirán ejecutándose en segundo plano para permitir una reconexión instantánea la próxima vez que abras el proyecto.

Para liberar memoria RAM y recursos del procesador cuando no estés trabajando en el proyecto, es necesario detener los servicios manualmente desde una terminal en tu máquina local:

#### Para detener los contenedores:
```bash
docker-compose stop
```

#### Para detener y eliminar los contenedores (sin borrar los datos):
```bash
docker-compose down
```