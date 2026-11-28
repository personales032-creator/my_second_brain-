OK lo que tenemos hecho por mi hasta ahora son las siguientes tablas que si bien se puede mejorar tenemos que pensar mejor talvez en los nombres o como las relaciones afectan a cada una entonces va haci el codigo :

# USUARIOS 
## (CUBRE EL RF-001 HASTA EL RF-008 )

- CREATE TABLE usuario (
    id_usuario INT AUTO_INCREMENT PRIMARY KEY,
    nombre VARCHAR(100) NOT NULL,
    email VARCHAR(100) UNIQUE NOT NULL,
    password_hash VARCHAR(255) NOT NULL,
    teléfono VARCHAR(15) NULL,
    rol ENUM('ADMINISTRADOR', 'BARBERO', 'CLIENTE') NOT NULL DEFAULT 'CLIENTE',
    estado ENUM('ACTIVO', 'INACTIVO') NOT NULL DEFAULT 'ACTIVO',
    token_recuperacion VARCHAR(255) NULL,
    token_expiracion DATETIME NULL,
    fecha_registro DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP
) ENGINE=InnoDB;

---
# BARBEROS 