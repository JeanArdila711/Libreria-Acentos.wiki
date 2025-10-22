### Arquitectura y Datos
Esta sección describe la arquitectura técnica del sistema Inkalab, incluyendo diagramas de despliegue, componentes y el modelo de datos.

## 📊 1.1 Diagrama de Despliegue
El diagrama de despliegue muestra cómo se distribuyen los componentes físicos del sistema Inkalab en diferentes nodos de hardware y software.
Componentes Principales:

Cliente Web: Navegador del usuario
Servidor de Aplicación: Procesa la lógica de negocio
Servidor de Base de Datos: Almacena información de usuarios, libros y transacciones
Servicios de IA: APIs para recomendaciones inteligentes
<img width="622" height="320" alt="image" src="https://github.com/user-attachments/assets/2ee5ea4f-c3a5-4037-a9b9-af7659242547" />
## 1.2 Diagrama de Componentes
El diagrama de componentes ilustra la estructura interna del sistema y las relaciones entre sus módulos principales.
# Componentes del Sistema:
# Frontend
Componente de UI: Interfaz de usuario
Gestor de Autenticación: Manejo de sesiones
Módulo de Búsqueda: Búsqueda de libros
Gestor de Favoritos: Lista personalizada
# Backend
API REST: Endpoints del servicio
Controladores: Lógica de negocio
Servicios: Operaciones específicas (búsqueda, recomendaciones)
Modelos: Representación de datos
# Base de Datos
Usuarios: Información de cuentas
Libros: Catálogo completo
Favoritos: Relación usuario-libro
Transacciones: Historial de compras
<img width="400" height="359" alt="image" src="https://github.com/user-attachments/assets/87e2fe02-2573-4356-ad7b-9b1bf243439f" />
## 1.3 Modelo de Datos
#  Usuario
CREATE TABLE users (
    user_id SERIAL PRIMARY KEY,
    username VARCHAR(50) UNIQUE NOT NULL,
    email VARCHAR(100) UNIQUE NOT NULL,
    password_hash VARCHAR(255) NOT NULL,
    full_name VARCHAR(100),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    last_login TIMESTAMP
);
# Libro
CREATE TABLE books (
    book_id SERIAL PRIMARY KEY,
    title VARCHAR(255) NOT NULL,
    author VARCHAR(100) NOT NULL,
    isbn VARCHAR(13) UNIQUE,
    description TEXT,
    price DECIMAL(10,2),
    cover_image_url VARCHAR(500),
    publication_year INTEGER,
    genre VARCHAR(50),
    stock INTEGER DEFAULT 0,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
#Favoritos
CREATE TABLE favorites (
    favorite_id SERIAL PRIMARY KEY,
    user_id INTEGER REFERENCES users(user_id) ON DELETE CASCADE,
    book_id INTEGER REFERENCES books(book_id) ON DELETE CASCADE,
    added_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    UNIQUE(user_id, book_id)
);
#Transacciones
CREATE TABLE transactions (
    transaction_id SERIAL PRIMARY KEY,
    user_id INTEGER REFERENCES users(user_id),
    book_id INTEGER REFERENCES books(book_id),
    quantity INTEGER DEFAULT 1,
    total_price DECIMAL(10,2),
    transaction_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    status VARCHAR(20) DEFAULT 'completed'
);
<img width="753" height="618" alt="image" src="https://github.com/user-attachments/assets/1b8fad44-e067-48e1-9daa-65c9ee2d9070" />
### 2. Corporate Image
¿Qué es Inkalab?
Inkalab es una plataforma web de compraventa de libros online que fusiona la tinta ("Ink") con el laboratorio ("Lab"), uniendo el arte clásico de la lectura con la innovación tecnológica.
Slogan

"La tecnología abre la puerta, los libros crean el universo"

## Características Principales

-Registro y autenticación de usuarios
-Búsqueda avanzada de libros
-Sistema de favoritos
-Catálogo completo
-Recomendaciones con IA
<img width="127" height="171" alt="image" src="https://github.com/user-attachments/assets/eed1513b-df36-4ae0-8f89-f44a8fec6dce" />
<img width="816" height="300" alt="image" src="https://github.com/user-attachments/assets/6b80065e-29c6-491a-95a1-93616e803d12" />
##Analysis & Results
<img width="834" height="552" alt="image" src="https://github.com/user-attachments/assets/eeb23466-219e-40a9-ad07-c32af6f2eabe" />
<img width="789" height="694" alt="image" src="https://github.com/user-attachments/assets/31d5ec30-33b8-4579-b9b6-7bb6b686a90c" />
<img width="805" height="545" alt="image" src="https://github.com/user-attachments/assets/b6e804ea-4ba5-4a93-bffb-6d0d2ac9c139" />



