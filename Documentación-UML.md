# 1. Diagrama Entidad-Relación (DER)
## Este diagrama representa la estructura de base de datos del sistema de reservas de aulas.

### Alumno: Almacena datos personales de los estudiantes (nombre, correo y carrera).

### Administrador: Contiene los datos del personal que gestiona el sistema (nombre, correo y contraseña).

### Aula: Describe las aulas disponibles, su ubicación, capacidad y recursos.

### Reserva: Registra cada solicitud de aula con fecha, hora, estado, y los IDs que enlazan con alumno, aula y administrador.

## Relaciones clave:

### Un Alumno puede hacer muchas Reservas.

### Un Administrador gestiona/aprueba muchas Reservas.

### Una Aula puede estar asociada a muchas Reservas.

![diagrama 1](https://github.com/J-Alejandro11/Reserva-Aulas-4090-21-14885/blob/main/img/img2.png)

# 2. Diagrama de Casos de Uso
## Este diagrama describe las funcionalidades principales del sistema desde el punto de vista de los usuarios (actores).

## Actores:

## Alumno

## Administrador

## Casos de uso del Alumno:

### Registrarse / Iniciar sesión con correo institucional.

### Ver disponibilidad y realizar reservas.

### Consultar y cancelar reservas.

### Ver reservas realizadas.

## Casos de uso del Administrador:

### Iniciar sesión.

### Aprobar o rechazar reservas.


### Gestionar aulas.

### Generar reportes.

## Relaciones:

### <<include>>: una funcionalidad depende de otra (ej., para reservar hay que iniciar sesión).

### <<extend>>: una funcionalidad puede extender otra (ej., consultar reservas puede implicar cancelar).

![diagrama 2](https://github.com/J-Alejandro11/Reserva-Aulas-4090-21-14885/blob/main/img/img1.png)
