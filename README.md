# StackSolver – Backend (Producto 3)

API GraphQL para la plataforma de intercambios de StackSolver, construida con
**Express**, **GraphQL** y **MongoDB** (driver oficial, sin Mongoose).

Práctica del Producto 3 de FP066 (UOC).

## Tecnologías

- Node.js 22 + Express 5
- GraphQL (`express-graphql`, `graphql`)
- MongoDB 7 (Atlas en la nube o Docker en local)
- Docker y Docker Compose
- GitHub Codespaces (devcontainer)

## Estructura del proyecto

```
├── server.js            # Punto de entrada: arranca Express y el endpoint /graphql
├── db.js                # Conexión a MongoDB e índices
├── schema.js            # Esquema GraphQL: tipos, queries y mutations
├── resolvers.js         # Lógica de cada operación del esquema
├── Dockerfile           # Imagen de la API
├── docker-compose.yml   # API + MongoDB con un solo comando
├── .devcontainer/       # Configuración de GitHub Codespaces
├── postman/             # Colección de pruebas de Postman
└── .env.example         # Plantilla de variables de entorno
```

## Cómo ejecutarlo

### Opción 1: GitHub Codespaces (sin instalar nada)

1. En el repositorio: **Code → Codespaces → Create codespace on main**.
2. Espera a que termine de preparar el entorno (instala las dependencias solo).
3. En la terminal:
   ```bash
   docker compose up -d --build
   ```
4. En la pestaña **PORTS**, abre el puerto **4000** y añade `/graphql` a la URL.

### Opción 2: Docker en local

Requisito: Docker Desktop.

```bash
git clone https://github.com/jadark-dev/P3-StackSolver-BackEnd.git
cd P3-StackSolver-BackEnd
docker compose up -d --build
```

Abre http://localhost:4000/graphql

| Comando | Qué hace |
|---|---|
| `docker compose ps` | Estado de los contenedores |
| `docker compose logs api` | Mensajes de la API |
| `docker compose down` | Para todo (los datos se conservan) |
| `docker compose down -v` | Para todo y borra los datos |

### Opción 3: Node + MongoDB Atlas

Requisito: Node.js 22.

```bash
npm ci
cp .env.example .env     # y rellena MONGODB_URI con tu usuario y contraseña de Atlas
npm start
```

Debe aparecer `Conectado a MongoDB!`. Abre http://localhost:4000/graphql

<!-- Variables de entorno: nunca se suben las reales, solo la plantilla -->
## Variables de entorno

| Variable | Descripción | Ejemplo |

| `MONGODB_URI` | Dirección de MongoDB | `mongodb://127.0.0.1:27017` (local) o la URI de Atlas |
| `PORT` | Puerto de la API | `4000` |

El archivo `.env` no se sube al repositorio (está en `.gitignore`).
Con Docker Compose no hace falta: las variables se definen en `docker-compose.yml`.

## Operaciones disponibles

### Queries
`getUsuarios` -> Lista todos los usuarios 
`getIntercambios` -> Lista todos los intercambios 
`obtenerSeleccion(usuarioId)` -> IDs de los intercambios que ha guardado un usuario 

### Mutations

`crearUsuario` / `actualizarUsuario` / `borrarUsuario` -> CRUD de usuarios 
`crearIntercambio` / `actualizarIntercambio` / `borrarIntercambio` -> CRUD de intercambios 
`guardarSeleccion` / `quitarDeSeleccion` -> Añadir o quitar un intercambio de la selección de un usuario 

## Ejemplos

Crear un usuario:
```graphql
mutation {
  crearUsuario(nombre: "Ana", email: "ana@ejemplo.com", password: "123456") {
    id
    nombre
    email
  }
}
```

Crear un intercambio:
```graphql
mutation {
  crearIntercambio(
    tipo: "oferta"
    titulo: "Clases de JavaScript"
    email: "ana@ejemplo.com"
    fecha: "2026-12-01"
    descripcion: "Ofrezco clases de JS a cambio de inglés"
    usuarioId: "ID_DEL_USUARIO"
  ) {
    id
    titulo
  }
}
```

Listar intercambios:
```graphql
{
  getIntercambios { id tipo titulo fecha usuarioId }
}
```

## Pruebas con Postman

Importa `postman/StackSolver-Producto 3.postman_collection.json` en Postman
y ejecuta las peticiones contra `http://localhost:4000/graphql`.

## Equipo

- [@jadark-dev](https://github.com/jadark-dev)
- [@asanchezcre-netizen](https://github.com/asanchezcre-netizen)
- [@MariaSC84](https://github.com/MariaSC84)
