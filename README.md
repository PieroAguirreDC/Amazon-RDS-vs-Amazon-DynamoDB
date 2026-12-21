# Amazon RDS vs Amazon DynamoDB con Terraform

Comparación práctica entre una base de datos **relacional** (Amazon RDS for MySQL) y una **NoSQL** (Amazon DynamoDB). Cada servicio se demuestra con un caso oficial de la documentación de AWS, reproducido por completo como **Infraestructura como Código** con Terraform: se crea con un comando, se prueba y se destruye sin dejar recursos ni costos.

![Terraform](https://img.shields.io/badge/Terraform-%3E%3D1.6-7B42BC?logo=terraform)
![AWS](https://img.shields.io/badge/AWS-RDS%20%7C%20DynamoDB%20%7C%20EC2-FF9900?logo=amazonaws)
![PHP](https://img.shields.io/badge/PHP-Apache-777BB4?logo=php)
![Bash](https://img.shields.io/badge/Bash-AWS%20CLI-4EAA25?logo=gnubash)

| Caso | Servicio | Tutorial oficial de AWS |
|---|---|---|
| [`rds-web/`](rds-web/) | Amazon RDS for MySQL + EC2 | [Create a web server and an Amazon RDS DB instance](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/TUT_WebAppWithRDS.html) |
| [`dynamodb-music/`](dynamodb-music/) | Amazon DynamoDB | [Getting started with DynamoDB](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/GettingStartedDynamoDB.html) y [Core components](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/HowItWorks.CoreComponents.html) |

## Qué demuestra este proyecto

- Pasar dos tutoriales de AWS hechos con clics a código Terraform reproducible.
- Diseñar el acceso a una base relacional con grupos de seguridad (la base no se expone a internet).
- Diseñar una tabla NoSQL a partir de sus patrones de acceso: clave de partición, clave de ordenamiento e índice secundario global.
- Medir la diferencia entre `Query` y `Scan` en DynamoDB (elementos leídos, capacidad consumida y tiempo).
- Trabajo en equipo con Git: ramas `feature/*`, Pull Requests a `develop` y commits con formato `tipo(alcance): descripción`.

## Estructura

```
.
├── rds-web/                 # Caso 1: servidor web + Amazon RDS for MySQL
│   ├── versions.tf          # providers, etiquetas y variables
│   ├── red.tf               # VPC predeterminada y grupos de seguridad
│   ├── rds.tf               # instancia MySQL y contraseña aleatoria
│   ├── ec2.tf               # servidor web Amazon Linux 2023
│   ├── user-data.sh         # instala Apache + PHP y configura la conexión
│   ├── app/SamplePage.php   # página de ejemplo del tutorial
│   └── outputs.tf           # URL de la página y endpoint de RDS
├── dynamodb-music/          # Caso 2: tabla Music en Amazon DynamoDB
│   ├── versions.tf          # provider y región
│   ├── tabla.tf             # tabla, claves e índice GenreAlbumTitle
│   ├── datos.tf             # 4 canciones oficiales + 100 de catálogo
│   ├── outputs.tf           # nombre de la tabla y elementos cargados
│   └── scripts/
│       ├── consultas.sh     # GetItem, Query y Scan con métricas
│       └── actualizar.sh    # UpdateItem
├── .gitattributes           # fuerza LF en .sh/.php/.tf (evita errores en la EC2)
└── .gitignore               # excluye estado y carpetas de Terraform
```

---

## Caso 1: servidor web con Amazon RDS for MySQL

### Arquitectura

```mermaid
flowchart LR
    U[Usuario] -- HTTP 80 --> EC2
    subgraph VPC["VPC predeterminada (us-east-1)"]
        EC2["EC2 t3.micro<br/>Apache + PHP<br/>SamplePage.php"]
        RDS[("RDS for MySQL 8.4<br/>db.t4g.micro<br/>sin acceso público")]
        EC2 -- MySQL 3306 --> RDS
    end
```

### Cómo funciona

1. Terraform genera una contraseña aleatoria para la base (nadie la escribe ni queda en el código).
2. Crea la instancia **RDS for MySQL 8.4** cifrada, con `publicly_accessible = false`, en un grupo de subredes de dos zonas de disponibilidad.
3. Crea una **EC2 con Amazon Linux 2023** e IMDSv2 obligatorio. Al arrancar, `user-data.sh` instala Apache y PHP, guarda los datos de conexión en `dbinfo.inc` **fuera de la carpeta pública** y publica `SamplePage.php`.
4. La página crea la tabla `EMPLOYEES` si no existe, permite registrar empleados (nombre y dirección) y los lista. Las entradas se escapan para evitar inyección SQL.

### Seguridad

| Grupo de seguridad | Entrada permitida |
|---|---|
| `ec2-rds-tutorial` | HTTP 80 desde internet |
| `rds-ec2-tutorial` | MySQL 3306 **solo** desde el grupo de la EC2 |

La base no tiene IP pública: solo el servidor web puede conectarse a ella.

---

## Caso 2: tabla Music en Amazon DynamoDB

### Diseño de la tabla

```mermaid
flowchart TB
    T["Tabla Music<br/>bajo demanda (PAY_PER_REQUEST)"]
    T --> PK["Clave primaria compuesta<br/>Artist (partición) + SongTitle (ordenamiento)"]
    T --> GSI["Índice global GenreAlbumTitle<br/>Genre (partición) + AlbumTitle (ordenamiento)<br/>proyección KEYS_ONLY"]
```

| Decisión | Por qué |
|---|---|
| `Artist` + `SongTitle` como clave | Permite traer una canción exacta o todas las de un artista sin leer la tabla completa |
| Índice `GenreAlbumTitle` | Permite buscar por género, una consulta que la clave principal no resuelve |
| Modo bajo demanda | Se paga por lectura y escritura; no hay capacidad que reservar |
| Recuperación a un punto en el tiempo y cifrado | Buenas prácticas recomendadas por el tutorial |

### Datos

- Las **4 canciones exactas** de la documentación de AWS, incluida una con atributos anidados (mapa y lista).
- Un **catálogo de 100 canciones** (10 artistas x 10 canciones, 5 géneros) generado con `setproduct` en Terraform, para que la diferencia entre `Query` y `Scan` sea visible.

En total se cargan **104 elementos**.

### Consultas que se comparan (`scripts/consultas.sh`)

| Operación | Pregunta | Devueltos | Leídos |
|---|---|---|---|
| `GetItem` | "Still in Love" de The Acme Band | 1 | 1 |
| `Query` (partición) | Canciones de "No One You Know" | 2 | 2 |
| `Query` (partición + `begins_with`) | Canciones de "Artista 03" que empiezan con "Cancion 0" | 9 | 9 |
| `Query` en el índice | Todo el género Rock | 22 | 22 |
| `Scan` con filtro | Todo el género Rock, sin índice | 22 | **104** |

La misma respuesta cuesta mucho más con `Scan`, porque lee toda la tabla y filtra después. Por eso en DynamoDB la tabla se diseña a partir de las consultas que se van a hacer.

---

## RDS vs DynamoDB

| Aspecto | Amazon RDS (MySQL) | Amazon DynamoDB |
|---|---|---|
| Modelo | Relacional: tablas, columnas y SQL | NoSQL clave-valor y documentos |
| Esquema | Fijo | Flexible: cada elemento puede tener atributos distintos |
| Red | Vive en una VPC, con subredes y grupos de seguridad | Servicio sin servidor, se accede por la API con IAM |
| Costo | Instancia por hora, aunque no se use | Por solicitud en modo bajo demanda |
| Consultas | SQL libre: joins, filtros, agregaciones | Por clave (`GetItem`, `Query`); `Scan` es costoso |
| Diseño | Normalizar tablas y relaciones | Elegir claves e índices según los patrones de acceso |
| Disponibilidad | Multi-AZ opcional | Replicación entre zonas incluida |
| Ideal para | Datos relacionales y consultas complejas | Alto volumen con accesos simples y predecibles |

---

## Despliegue

### Requisitos

| Herramienta | Versión |
|---|---|
| [Terraform](https://developer.hashicorp.com/terraform/install) | 1.6 o superior |
| [AWS CLI](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html) | v2, con credenciales configuradas (`aws configure`) |
| Git Bash o una terminal Bash | para los scripts de DynamoDB |
| Python 3 | solo para dar formato a la salida de `consultas.sh` |

Todo se crea en **us-east-1**. Los tipos de instancia (`t3.micro` y `db.t4g.micro`) están dentro del plan gratuito de AWS, pero conviene destruir los recursos apenas termine la prueba.

```bash
git clone https://github.com/PieroAguirreDC/Amazon-RDS-vs-Amazon-DynamoDB.git
cd Amazon-RDS-vs-Amazon-DynamoDB
```

Si usas un perfil de AWS distinto del predeterminado:

```bash
export AWS_PROFILE=mi-perfil          # Bash
$env:AWS_PROFILE = "mi-perfil"        # PowerShell
```

### Caso 1: `rds-web`

```bash
cd rds-web
terraform init
terraform apply          # escribir "yes"; RDS tarda entre 5 y 10 minutos
terraform output pagina_web
```

Abre la URL de `pagina_web` en el navegador después de 2 a 3 minutos (lo que tarda la EC2 en instalar Apache y PHP) y registra algunos empleados.

Para eliminar todo:

```bash
terraform destroy        # escribir "yes"
cd ..
```

### Caso 2: `dynamodb-music`

```bash
cd dynamodb-music
terraform init
terraform apply          # crea la tabla y carga los 104 elementos
export AWS_DEFAULT_REGION=us-east-1
bash scripts/consultas.sh    # compara GetItem, Query y Scan
bash scripts/actualizar.sh   # cambia el álbum de "Look Out, World"
```

Los resultados también se pueden ver en la consola de AWS: **DynamoDB → Tablas → Music → Explorar elementos**.

Para eliminar todo:

```bash
terraform destroy        # escribir "yes"
cd ..
```

### Notas

- El archivo `terraform.tfstate` contiene la contraseña de la base de datos; por eso está en `.gitignore` y nunca se sube al repositorio.
- `.gitattributes` fuerza saltos de línea LF: si `user-data.sh` llega a la EC2 con saltos de Windows (CRLF), la página no se instala.
- `multi_az` está en `false` para la demostración; en producción se activaría para tener una copia en espera en otra zona.

---

## Flujo de trabajo en equipo

| Rama | Uso |
|---|---|
| `main` | Versión final |
| `develop` | Integración de los dos casos |
| `feature/rds-web`, `feature/dynamodb-music` | Trabajo de cada integrante; entra a `develop` por Pull Request |

Commits con el formato `tipo(alcance): descripción`, por ejemplo `feat(rds): Agregar instancia base de datos MySQL` o `feat(dynamodb): agregar tabla de musica con el indice de albumes por genero`.

## Autores

| Integrante | Caso |
|---|---|
| [Piero Aguirre](https://github.com/PieroAguirreDC) | Amazon RDS (`rds-web/`) |
| [Fabrizio Montero](https://github.com/fabriziomontero36-cyber) | Amazon DynamoDB (`dynamodb-music/`) |

Proyecto del curso Infraestructura como Código, Universidad Privada Antenor Orrego (UPAO), 2026.
