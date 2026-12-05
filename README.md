# Kata 5 - Servicios Web REST con Javalin y Balanceo de Carga Dinámico con NGINX y Consul

El objetivo de esta entrega consiste en exponer dos microservicios HTTP independientes desarrollados con **Javalin** (`fibonacci-service` y `primes-service`) bajo contratos REST en JSON, registrarlos dinámicamente en **HashiCorp Consul** con comprobación activa de salud (`/health`) y enrutar el tráfico de forma dinámica a través de **NGINX** sin direcciones IP estáticas ni reinicios ante caídas o altas de réplicas.

---

## Enlace al vídeo explicativo

* **Vídeo demostrativo:** [Vídeo kata5](https://www.youtube.com/watch?v=1ihCXzhMEjM)

---

## Entorno, Versiones y Dependencias

* **Lenguaje y JDK:** Java 25
* **Gestor de construcción y empaquetado:** Maven
* **Framework Web REST:** Javalin `7.2.4`
* **Serialización JSON:** Google Gson `2.14.0`
* **Contenedores y Orquestación Local:** Docker & Docker Compose
  * **Consul:** `hashicorp/consul:2.1.0` (Puerto HTTP/UI `8500`, Puerto DNS `8600`)
  * **NGINX:** `nginx:stable` (Puerto público `127.0.0.1:8080` $\rightarrow$ `80`)

---

## Estructura del Proyecto

El repositorio sigue una estructura multimódulo Maven junto con el directorio de infraestructura del balanceador:

```text
kata5/
├── fibonacci-service/
│   ├── src/main/java/kata5/
│   │   ├── Main.java          # Punto de entrada CLI (id, host, port, consulUrl).
│   │   └── Webservice.java    # Servidor Javalin, cálculo de Fibonacci, validación HTTP y autorregistro en Consul.
│   └── pom.xml
├── primes-service/
│   ├── src/main/java/kata5/
│   │   ├── Main.java          # Punto de entrada CLI (id, host, port, consulUrl).
│   │   └── Webservice.java    # Servidor Javalin, cálculo de números primos, validación HTTP y autorregistro en Consul.
│   └── pom.xml
├── series-client/
│   ├── src/main/java/kata5/
│   │   └── Main.java          # Cliente HTTP asíncrono (HttpClient) que consulta ambas rutas y audita la cabecera X-Node.
│   └── pom.xml
├── load-balancer/
│   ├── compose.yaml           # Despliegue de Consul y NGINX en red compartida de Docker.
│   ├── webservice.conf        # Configuración de upstreams dinámicos con resolución DNS SRV hacia Consul.
│   ├── start.sh               # Script de arranque de infraestructura y réplicas.
│   └── check                  # Endpoint de consulta rápida de salud en Consul.
├── .gitignore                 # Exclusión estricta de target/, binarios y configuración local del IDE.
└── README.md
```

---

## Topología de Red y Contratos de Comunicación

### 1. Correspondencia entre Rutas Públicas, Upstreams y Consul

| Ruta Pública (NGINX :8080) | Bloque `upstream` en NGINX | Servicio en Consul | Réplicas Desplegadas (Host) |
| :--- | :--- | :--- | :--- |
| `GET /api/v1/fibonacci/?n={k}` | `fibonacci_1` | `fibonacci_service_v1` | `f1` (`:8081`), `f2` (`:8082`), `f3` (`:8083`) |
| `GET /api/v1/primes/?n={k}` | `primes_1` | `primes_service_v1` | `p1` (`:8084`), `p2` (`:8085`) |

* **Resolución dinámica:** NGINX utiliza `resolver consul:8600 valid=5s;` junto a `server service.consul service=<nombre_servicio> resolve;` dentro de zonas compartidas (`zone`), descubriendo instancias mediante registros DNS SRV de Consul sin configurar IPs ni puertos fijos.
* **Conectividad contenedor-anfitrión:** Los servicios Java se ejecutan en el host y se registran en Consul anunciando `host.docker.internal` como dirección alcanzable desde los contenedores Docker, exponiendo `GET /health` cada `5s`.

### 2. Contrato REST de los Microservicios

Ambos servicios devuelven `Content-Type: application/json` e incluyen la cabecera personalizada **`X-Node: <id>`** para identificar qué réplica procesó la solicitud:

* **Petición válida (`HTTP 200 OK`):**
  * `GET http://localhost:8080/api/v1/primes/?n=6`
  * Respuesta: `[2,3,5,7,11,13]`
* **Petición inválida (`HTTP 400 Bad Request`):**
  * `GET http://localhost:8080/api/v1/primes/?n=-2` (o parámetro ausente / no numérico / fuera de rango)
  * Respuesta: `{"error":"El parámetro 'n' debe estar entre 1 y 100"}`
* **Ruta no registrada (`HTTP 404 Not Found`):**
  * Cualquier ruta distinta a `/api/v1/fibonacci/` o `/api/v1/primes/` en el puerto `8080`.

---

## Cómo Compilar y Ejecutar desde Cero

### 1. Clonar el repositorio y empaquetar los módulos
```bash
git clone [https://github.com/PedroCristo05/kata5.git](https://github.com/PedroCristo05/kata5.git)
cd kata5

mvn -f fibonacci-service/pom.xml clean package
mvn -f primes-service/pom.xml clean package
mvn -f series-client/pom.xml clean package
```

### 2. Levantar Consul y NGINX
Con Docker Desktop en ejecución, entra en `load-balancer` y arranca los contenedores:
```bash
cd load-balancer
docker compose up -d --wait
```
* **Interfaz web de Consul:** `http://localhost:8500`

### 3. Arrancar las réplicas de los microservicios
En entornos Unix/Git Bash puede ejecutarse `./start.sh`. En Windows (PowerShell), lanza cada instancia en una terminal dentro de `load-balancer`:
```powershell
java -jar ..\fibonacci-service\target\fibonacci-service-1.0.jar f1 localhost 8081 http://localhost:8500
java -jar ..\fibonacci-service\target\fibonacci-service-1.0.jar f2 localhost 8082 http://localhost:8500
java -jar ..\fibonacci-service\target\fibonacci-service-1.0.jar f3 localhost 8083 http://localhost:8500
java -jar ..\primes-service\target\primes-service-1.0.jar p1 localhost 8084 http://localhost:8500
java -jar ..\primes-service\target\primes-service-1.0.jar p2 localhost 8085 http://localhost:8500
```

### 4. Ejecutar el cliente de prueba
Ejecuta `series-client/src/main/java/kata5/Main.java` desde IntelliJ IDEA (`Shift + F10`) o por consola:
```bash
java -jar series-client/target/series-client-1.0.jar
```

---

## Repetición Deliberada y Flujo Git

Siguiendo la metodología de repetición deliberada de la asignatura, el desarrollo se ejecutó en tres ramas independientes integradas finalmente en la rama principal **`master`**:

1. **`develop1`:** Primera implementación completa de ambos microservicios (`fibonacci-service` y `primes-service`), validación REST `200`/`400`, configuración dinámica de NGINX con Consul y cliente multi-ruta `series-client`.
2. **`develop2`:** Segunda repetición partiendo de la base inicial para consolidar la creación de módulos Maven, scripts de despliegue y pruebas de tolerancia a fallos.
3. **`develop3`:** Tercera repetición utilizada para la demostración grabada en vídeo e integrada en `master`.
4. **`master`:** Rama principal estable con la entrega final evaluable y esta documentación.
