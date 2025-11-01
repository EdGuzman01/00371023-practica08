# Laboratorio 8 - Integración con PostgreSQL

## Respuestas a las Preguntas

### 1. ¿Cuál es la diferencia entre autenticación y autorización?

**Autenticación** es verificar **quién eres** - confirmar la identidad del usuario mediante credenciales como email y contraseña.

**Autorización** es determinar **qué puedes hacer** - verificar los permisos y acceso que tiene un usuario autenticado.

**Ejemplo en este laboratorio:**
- **Autenticación:** El endpoint `/signin` verifica que `jerry@example.com` con contraseña `password123` sea un usuario válido
- **Autorización:** El middleware `verifyToken` verifica que el usuario tenga permiso para acceder a endpoints como `/users`, `/users/:id`, etc.

### 2. ¿Cuál es la función del token JWT en la guía?

El token JWT tiene **tres funciones principales**:

1. **Autenticación sin estado**: Permite al servidor verificar la identidad del usuario sin almacenar sesiones
2. **Transporte seguro de información**: Contiene datos del usuario (id, email) en formato JSON seguro
3. **Control de acceso**: Se usa como "llave" para acceder a endpoints protegidos mediante el header `Authorization: Bearer <token>`

**Flujo:**
- Usuario hace login → Servidor genera JWT
- Cliente envía JWT en cada request → Servidor verifica token
- Token válido → Acceso permitido a recursos protegidos
