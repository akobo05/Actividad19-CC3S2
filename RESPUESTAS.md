# Actividad 19: Arquitectura y desarrollo de microservicios

### Bloque 1
### 1. Evolución de la Arquitectura
La industria ha transitado por tres etapas principales para resolver la complejidad del software:

* **Monolito**: Una única unidad de despliegue donde toda la lógica de negocio, interfaz y acceso a datos residen juntos. Es simple al inicio, pero escala mal.
* **SOA (Arquitectura Orientada a Servicios)**: Un intento previo de desacoplamiento mediante servicios, pero a menudo dependía de un "Enterprise Service Bus" (ESB) centralizado e inteligente que generaba nuevos cuellos de botella y complejidad.
* **Microservicios**: La evolución actual que busca servicios pequeños, con "tuberías tontas y extremos inteligentes" (*smart endpoints, dumb pipes*), totalmente desacoplados y enfocados en una única capacidad de negocio.

### 2. Críticas al Monolito y Casos de Uso
El monolito se vuelve costoso de operar debido al fuerte acoplamiento (un cambio pequeño puede romper todo el sistema) y a las cadencias de despliegue reducidas (hay que recompilar y desplegar todo el "gigante" para una sola funcionalidad).

**Casos donde el monolito falla:**
1.  **E-commerce con picos estacionales (ej. Black Friday)**: En un monolito, si el módulo de "Pagos" recibe mucho tráfico, debes escalar toda la aplicación (incluyendo módulos que no se usan, como "Inventario" o "Perfil de Usuario"), lo cual es ineficiente y costoso en recursos.
2.  **SaaS Multi-tenant en crecimiento**: Cuando diferentes clientes requieren personalizaciones o velocidades de iteración distintas, un monolito obliga a todos a moverse al ritmo del componente más lento o inestable, dificultando la entrega continua.

### 3. Definiciones Clave
* **Microservicio**: Es una unidad de despliegue independiente diseñada en torno a **una única capacidad de negocio**. Su contrato con el mundo exterior está estrictamente definido por su **API**, lo que le permite ser desarrollado, desplegado y escalado sin afectar a otros.
* **Aplicación de Microservicios**: No es solo un grupo de servicios, sino un ecosistema que requiere componentes de soporte vitales como un **Gateway** (puerta de entrada unificada), **Balanceo de carga** (distribución de tráfico) y **Observabilidad** (para ver qué ocurre dentro mediante logs, métricas y trazas).

### 4. Desventajas, Retos y Mitigaciones
Adoptar microservicios introduce la complejidad de los sistemas distribuidos.

| Reto | Descripción | Mitigación |
| :--- | :--- | :--- |
| **Redes y Seguridad** | La comunicación ya no es local (en memoria), sino a través de la red, introduciendo latencia y superficies de ataque. | Uso de contratos estrictos (**OpenAPI**), mTLS y políticas de red. |
| **Orquestación** | Coordinar el ciclo de vida de cientos de contenedores manualmente es imposible. | Uso de orquestadores como **Kubernetes** para gestionar el estado deseado. |
| **Consistencia de Datos** | Cada servicio tiene su propia BD; no existen las transacciones ACID globales tradicionales. | Implementación de **Patrones de Sagas** (transacciones distribuidas) y consistencia eventual. |
| **Testing Distribuido** | Probar un flujo que atraviesa 5 servicios es complejo y frágil. | Uso de **Pruebas de Contrato** y **Trazabilidad Distribuida** (ej. Jaeger) para depurar. |

### 5. Principios de Diseño
* **DDD (Domain-Driven Design)**: Es fundamental para trazar los límites de cada microservicio. Se utilizan los "Bounded Contexts" (Contextos Delimitados) para asegurar que cada servicio modelo un dominio específico (ej. "Facturación") sin mezclarse con otros.
* **DRY (Don't Repeat Yourself) con precaución**: En microservicios, compartir demasiado código (librerías comunes para todo) puede crear un "acoplamiento oculto". A veces es preferible una **duplicación controlada** de código pequeño en lugar de forzar a dos servicios a depender de la misma librería compartida que, si cambia, rompe ambos.

### Bloque 2: 
 Todas las evidencias de elaboración de la arquitectura se encuentran en la carpeta evidencia