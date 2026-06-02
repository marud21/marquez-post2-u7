# hexagonal — U7 Post-Contenido 2

Módulo de gestión de productos implementado con **Arquitectura Hexagonal (Ports & Adapters)** usando Spring Boot 3.

---

## Diagrama de Arquitectura

```
┌─────────────────────────────────────────────────────────┐
│                    ADAPTADORES (adapter/)                │
│                                                         │
│  [Driving]  ProductoController  ──────────────────────┐ │
│             (adapter/in/web)                           │ │
│                                                        ▼ │
│          ┌──────────────────────────────────────────┐  │ │
│          │            DOMINIO (domain/)              │  │ │
│          │                                          │  │ │
│          │  ┌─ port/in/ ────────────────────────┐  │  │ │
│          │  │  CrearProductoUseCase              │  │  │ │
│          │  │  ListarProductosUseCase            │◄─┘  │ │
│          │  │  ActualizarStockUseCase            │     │ │
│          │  └────────────────────────────────────┘     │ │
│          │                                          │  │ │
│          │  ProductoDomainService (Java puro)       │  │ │
│          │  Producto, Excepciones de negocio        │  │ │
│          │                                          │  │ │
│          │  ┌─ port/out/ ───────────────────────┐  │  │ │
│          │  │  ProductoRepositoryPort            │──┼──┘ │
│          │  └────────────────────────────────────┘  │    │
│          └──────────────────────────────────────────┘    │
│                                                    │     │
│  [Driven]  ProductoRepositoryAdapter  ◄────────────┘     │
│            ProductoJpaEntity, ProductoJpaRepository      │
│            (adapter/out/persistence)                     │
└─────────────────────────────────────────────────────────┘
```

### Regla fundamental
- El **dominio** no conoce Spring ni JPA — es Java puro, testeable sin contexto
- Los **adaptadores** implementan los puertos y sí pueden usar frameworks
- `BeanConfiguration` es el único punto donde Spring "toca" el dominio

---

## Estructura de paquetes

```
com.example.hexagonal/
├── domain/
│   ├── model/
│   │   ├── Producto.java                  ← POJO puro (sin anotaciones JPA/Spring)
│   │   ├── StockInsuficienteException.java
│   │   ├── PrecioInvalidoException.java
│   │   └── ProductoNotFoundException.java
│   ├── port/
│   │   ├── in/
│   │   │   ├── CrearProductoUseCase.java
│   │   │   ├── ListarProductosUseCase.java
│   │   │   └── ActualizarStockUseCase.java
│   │   └── out/
│   │       └── ProductoRepositoryPort.java
│   └── service/
│       └── ProductoDomainService.java     ← Sin @Service
├── adapter/
│   ├── in/web/
│   │   ├── ProductoController.java
│   │   └── GlobalExceptionHandler.java
│   └── out/persistence/
│       ├── ProductoJpaEntity.java         ← Único lugar con anotaciones JPA
│       ├── ProductoJpaRepository.java
│       └── ProductoRepositoryAdapter.java
├── config/
│   └── BeanConfiguration.java            ← Único punto de wiring Spring-Dominio
└── HexagonalApplication.java
```

---

## Cómo ejecutar

```bash
mvn clean package     # compilar y empaquetar
mvn spring-boot:run   # iniciar en http://localhost:8080
```

Consola H2: `http://localhost:8080/h2-console` — JDBC URL: `jdbc:h2:mem:hexagonaldb`

---

## Endpoints y pruebas curl

**GET — lista vacía:**
```bash
curl -s http://localhost:8080/api/productos
```
```json
[]
```

**POST — crear producto:**
```bash
curl -s -X POST http://localhost:8080/api/productos \
  -H "Content-Type: application/json" \
  -d '{"nombre":"Laptop","descripcion":"Dell XPS 15","precio":2500.00,"stock":10}'
```
```json
{"id":1,"nombre":"Laptop","descripcion":"Dell XPS 15","precio":2500.00,"stock":10}
```

**POST — precio inválido (→ 400):**
```bash
curl -s -X POST http://localhost:8080/api/productos \
  -H "Content-Type: application/json" \
  -d '{"nombre":"Test","precio":-10,"stock":5}'
```
```json
{"error":"El precio debe ser mayor a cero"}
```

**GET — buscar por ID inexistente (→ 404):**
```bash
curl -s http://localhost:8080/api/productos/99
```
```json
{"error":"Producto 99 no encontrado"}
```

**PATCH — reducir stock:**
```bash
curl -s -X PATCH "http://localhost:8080/api/productos/1/stock?cantidad=3"
```
```json
{"id":1,"nombre":"Laptop","descripcion":"Dell XPS 15","precio":2500.00,"stock":7}
```

**PATCH — stock insuficiente (→ 400):**
```bash
curl -s -X PATCH "http://localhost:8080/api/productos/1/stock?cantidad=999"
```
```json
{"error":"Stock insuficiente. Disponible: 7"}
```
