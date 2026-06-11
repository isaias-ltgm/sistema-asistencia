# Sistema de Control de Asistencia de Empleados
### Employee Attendance System

Aplicación web para el registro y gestión de asistencia de un colegio, desarrollada en PHP puro con arquitectura MVC desde cero, Programación Orientada a Objetos (POO), PDO y MariaDB como base de datos.

---

## 1. Descripción del Negocio
## 1. Descripción del Negocio

La **Institución Educativa "Hipólito Unanue"** es un centro educativo público enfocado en brindar formación integral a estudiantes de educación básica. Para garantizar la continuidad pedagógica y el cumplimiento de las metas institucionales, la entidad cuenta con una plantilla de personal compuesta por directivos, personal administrativo y, principalmente, **docentes** encargados del dictado de clases en diferentes niveles.

El negocio central de este sistema gira en torno a la **gestión del talento humano y el control operativo diario**. La institución clasifica a su personal bajo dinámicas laborales muy específicas:

* **Condición Laboral:** El personal se divide estrictamente entre colaboradores **Nombrados** (con estabilidad laboral fija) y **Contratados** (bajo regímenes de periodos determinados).
* **Distribución por Aula:** A diferencia de una empresa convencional, los empleados (docentes) están directamente vinculados a una carga operativa definida por un **Grado** (ej. 1ro, 2do, 5to) y una **Sección** (ej. A, B, C), lo que vuelve crítico el seguimiento de quién está a cargo de cada aula.
* **Estructura Organizacional:** Las funciones, responsabilidades y escalas salariales se rigen mediante **Cargos** predefinidos (Docente, Auxiliar, Director, etc.), lo que permite segmentar las obligaciones del personal.

El éxito operativo de la institución depende directamente de la puntualidad y el cumplimiento de las jornadas laborales. Por lo tanto, el negocio requiere registrar de forma transparente y en tiempo real el estado de asistencia diario (**Asistió, Tardanza, Faltó**), permitiendo a la administración (Superadmins y Admins) tomar decisiones correctas sobre la permanencia, control de tiempos y la gestión de reportes de cumplimiento para las entidades educativas superiores.

---

## 2. Problema y Solución
No pueden poner sus asistencias de los docentes y empleados de la limpieza y otros,
ya que al momento de sus pagos no se sabe las horas exactas que trabajo

### Problema Identificado
Control de asistencia para docentes y los demas empleados 
### Causas
falta de pago por horas de trabajo inconpleta 

### Efectos
avces hay protestas por que sus pagos no coicide ya 
dicen que trabajaron mas horas y a la otra semana no quieren venir.
por que sus paga no  es la correcta 

### Solución Propuesta
Registro de asistencia por medio de escaneo del QR del DNI
---

## 3. Preanálisis

## Viabilidad Económica
Stack completamente open source y gratuito (PHP, MariaDB, Apache, Git)
Entorno de desarrollo levantable localmente con XAMPP sin costo
No se requieren licencias de software adicionales

## Viabilidad Operacional
Los usuarios solo necesitan un navegador web para acceder
Administrable de forma remota una vez desplegado
La separación en módulos facilita la capacitación del persona

### Alcance del Sistema
* **Dentro del alcance**
* Autenticación con sesiones PHP y roles (administrador / empleado)
* Módulo de empleados: CRUD completo
* Módulo de asistencia: registro de entrada/salida
* Dashboard con resumen de asistencias del día
* Layouts reutilizables (header, footer, navbar) — principio DRY
* **Fuera del alcance**
* Integración con dispositivos biométricos
* Módulo de nómina o cálculo de salarios
* Aplicación móvil nativa (iOS / Android)
* Notificaciones por correo o SMS
* Integración con sistemas ERP externos

---

## 4. Análisis de Requisitos
falta 
### 4.1 Requisitos Funcionales
falta
### 4.2 Requisitos No Funcionales
falta
---

## 5. Stack Tecnológico
<img width="887" height="318" alt="image" src="https://github.com/user-attachments/assets/59295d9b-9307-4b65-8d6c-e58cbfddd5de" />

---

## 6. Arquitectura del Proyecto
* **Los 4 pilares de POO en el proyecto:**

### Flujo de una Petición
![Flujo de una Petición MVC](<img width="590" height="456" alt="image" src="https://github.com/user-attachments/assets/59ff75ad-4465-4e75-9ca3-8164401d7711" />
)

### Estructura del Proyecto

El sistema está desarrollado bajo el patrón arquitectónico **MVC (Modelo-Vista-Controlador)** con una separación estricta de responsabilidades por capas. La distribución física de los archivos y directorios del proyecto se organiza de la siguiente manera:

```text
EMPLOYEE-ATTENDANCE-SYSTEM/
│
├── 📂 app/                      # Núcleo de la aplicación (Backend lógico)
│   ├── 📂 config/               # Configuración global y variables de entorno del sistema
│   ├── 📂 controllers/          # Controladores (Intermediarios que gestionan las peticiones HTTP)
│   │   └── EmpleadosController.php
│   ├── 📂 core/                 # Componentes base del framework (Controlador padre, enrutador)
│   │   └── Database.php         # Conexión centralizada a la Base de Datos mediante PDO
│   ├── 📂 models/               # Modelos (Capa de datos encargada de interactuar con MariaDB)
│   │   ├── Empleado.php
│   │   ├── Cargo.php
│   │   └── Asistencia.php
│   ├── 📂 views/                # Vistas (Interfaz gráfica basada en plantillas PHP/HTML)
│   │   └── 📂 empleados/
│   │       ├── reportes.php
│   │       └── registro.php
│   └── index.php                # Front Controller interno
│
├── 📂 public/                   # Directorio raíz público expuesto en el servidor web
│   ├── 📂 css/                  # Estilos UI del Dashboard de Asistencia
│   ├── 📂 js/                   # Scripts JavaScript (Peticiones asíncronas / AJAX para interactuar con la API)
│   └── .htaccess                # Configuración de Apache para reescritura de URLs limpias
│
├── .env                         # Credenciales de base de datos y variables de entorno locales
├── .env.example                 # Plantilla de ejemplo para variables de entorno
├── .gitignore                   # Archivos y directorios excluidos de Git (como .env)
├── CONCEPTS.md                  # Documentación teórica auxiliar de conceptos
└── README.md                    # Manual y documentación principal del proyecto

---

## 7. Instalación
Requisitos previos
PHP 8+
Servidor web local o hosting
MariaDB / MySQL
Pasos
# 1. Clonar el repositorio
git clone https://github.com/ojitoslanda/employee-attendance-system.git
cd employee-attendance-system

# 2. Configurar variables de entorno
cp .env.example .env
# Editar .env con tus credenciales de base de datos

# 3. Crear la base de datos


# 4. Apuntar el servidor web a la carpeta public/


### TRELLO
![Tablero de Trello](ruta_de_tu_imagen_aqui)

### DIAGRAMA DE FIGMA UI/UX
![Diseño de Interfaz en Figma](<img width="1102" height="822" alt="image" src="https://github.com/user-attachments/assets/78580fa3-29a4-44af-90ec-da263580b639" />
)
(  <img width="1097" height="803" alt="image" src="https://github.com/user-attachments/assets/7f6381c9-f930-4600-9b4c-0870b2c72f7b" />
)
( <img width="1085" height="791" alt="image" src="https://github.com/user-attachments/assets/711e7b3c-c774-4a80-a1f0-ae6d8f0d9556" />
)

---

## 9. Base de Datos
create database senai_asistencia;
use senai_asistencia;


create table cargo (
id_cargo int auto_increment primary key,
nombre_cargo varchar(50) not null
)ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_general_ci;

create table empleado(
id_empleado int primary key auto_increment,
nombre varchar(100) not null,
apellido varchar(100) not null,
dni varchar(8) unique not null,
celular varchar(20),
correo varchar (100) not null unique,
id_cargo int not null,
fecha_registro timestamp default current_timestamp,
foreign key (id_cargo) references cargo(id_cargo)
)ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_general_ci;

create table usuario(
id_usuario int auto_increment primary key,
roles enum('admin', 'superadmin') default 'admin',
nombre_usuario varchar (150) not null,
clave varchar(250) not null
)ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_general_ci;

create table asistencia(
id_asistencia int auto_increment primary key,
fecha date not null,
hora_entrada timestamp default current_timestamp not null,
hora_salida timestamp default current_timestamp not null,
estado enum('asistio', 'tardanza', 'falto') default 'falto' not null,
id_empleado int not null,
foreign key (id_empleado) references empleado(id_empleado) ON DELETE CASCADE
)ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_general_ci;

### Diagrama Entidad-Relación (DER)
![Diagrama Entidad Relación]( <img width="1024" height="820" alt="image" src="https://github.com/user-attachments/assets/1bfa88e6-bdaf-41ee-89f4-95e395ba6cac" />
     )
### Modelo Relacional (MR)
![Modelo Relacional](<img width="1260" height="757" alt="image" src="https://github.com/user-attachments/assets/de72d461-6f7a-47e8-93a9-22785b94cb35" />
)

### Cardinalidades

Las cardinalidades describen cuántos registros de una tabla se relacionan con cuántos de otra.

cargo → empleado (1:N) Un cargo puede estar asignado a muchos empleados. Un empleado solo puede tener un cargo.

cargo (1) -----< empleado (N)
empleado → asistencia (1:N) Un empleado puede tener muchos registros de asistencia (uno por día). Cada registro de asistencia pertenece a un solo empleado.

empleado (1) -----< asistencia (N)
usuario La tabla usuario es independiente. No se relaciona con empleado ni con asistencia. Representa las cuentas de acceso al sistema (administradores), no a los empleados.
