# 📚 Proyecto Backend E-Learning

## 1. Descripción
Sistema backend para una plataforma de e-learning que permite gestionar usuarios, cursos, lecciones, inscripciones y recursos multimedia. El proyecto se desarrollará en **Node.js (Express)** con **PostgreSQL** y **Prisma** como ORM.

## 2. Requisitos Funcionales

 **Usuarios**
   - Registro y autenticación con JWT.
   - Roles: administrador, instructor, estudiante.
   - Perfil editable (nombre, email, contraseña cifrada con bcrypt)
   **Cursos**
   - CRUD de cursos (solo administrador/instructor).
   - Cada curso tiene título, descripción, imagen (Cloudinary opcional).
   - Relación con instructor creador.
   **Lecciones**
   - CRUD de lecciones asociadas a un curso.
   - Cada lección tiene título, contenido (texto/video).
   **Inscripciones**
   - Estudiantes pueden inscribirse a cursos.
   - Un usuario puede estar en múltiples cursos.
   - Listado de estudiantes inscritos por curso.
   **Autenticación**
   - JWT para acceso a endpoints protegidos.
   - Login y logout.
   - Middleware para validar roles.
   **Imágenes**
   - Subida de imágenes de cursos con Cloudinary.
   -Subida de videos de explicaciones de cloudinary.
   **Documentación**
   - Documentación de la API con Swagger o Postman Collection.
   - README con instrucciones de instalación y uso.
   
## 3. Requisitos No Funcionales
   - Backend en Node.js (Express).
- Base de datos: PostgreSQL.
- ORM: Prisma.
- Seguridad:
  - Contraseñas cifradas con bcrypt.
  - JWT para autenticación.
- Estilo de commits: Conventional Commits.
- Flujo de ramas: Git Flow (`main`, `develop`, `feature/*`).
- Despliegue futuro en contenedor (Docker/Kubernetes).

## 4. Entregables por Iteración

1. `requirements.md` ✅  
2. `schema.prisma` con entidades y migraciones SQL.  
3. Endpoints REST por módulo (usuarios, cursos, lecciones, inscripciones).  
4. Tests básicos para cada módulo.  
5. README con instrucciones de instalación y ejecución.  
6. Swagger o Postman collection documentando la API.

## 5. Metodología de Trabajo

- **Agile Scrum**
  -Uso de jira para tener todo en epic historia etc
  - Sprint cortos (iteraciones de 1 semana).
  - Entregables funcionales en cada iteración.
  - Revisión y mejora continua.

  ## 6. Ciclo de Vida del Software aplicado

- **Requisitos:** este documento (`requirements.md`).  
- **Análisis:** derivación de entidades, relaciones y casos de uso.  
- **Diseño:** `schema.prisma` y arquitectura de carpetas.  
- **Implementación:** desarrollo de endpoints y lógica de negocio.  
- **Pruebas:** test unitarios y de integración.  
- **Despliegue:** ejecución en contenedor/Docker/Kubernetes.  
- **Mantenimiento:** soporte, fixes y evolución.  
- **Documentación:** README, Swagger/Postman, comentarios de código.