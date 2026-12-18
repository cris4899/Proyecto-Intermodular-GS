# MesaYa — Carta digital, alérgenos y pedidos en mesa para restaurantes de la campiña cordobesa

> **Anteproyecto** · Proyecto Intermodular de 2º DAM · Curso 2026/27

| | |
|---|---|
| **Alumno** | Cristóbal Millán Cabezas |
| **Ciclo** | 2º Desarrollo de Aplicaciones Multiplataforma (DAM) |
| **Centro** | IES Luis Carrillo de Sotomayor |
| **Tutora** | Ana Isabel Cívico Mendoza |
| **Producto** | MesaYa (app Android en .NET MAUI + panel web en Vercel) |

## Índice

1. [Introducción](#1-introducción)
2. [Objetivos](#2-objetivos)
3. [Marco teórico-metodológico](#3-marco-teórico-metodológico)

---

## 1. Introducción

En localidades de la campiña cordobesa como **Baena, Castro del Río, Montilla o Lucena**, muchos establecimientos de hostelería no tienen carta digital o se limitan a publicar fotos de la carta en redes sociales. Así, vecinos y visitantes no pueden consultar con antelación los platos, los precios actualizados ni, sobre todo, los **alérgenos** de cada plato, algo crítico para personas celíacas o con alergias e intolerancias alimentarias. Dentro del local, los pedidos siguen dependiendo de que el camarero pase por la mesa y de comandas en papel, lo que provoca esperas y errores cuando el salón está lleno. A esto se suma la cobertura móvil irregular en algunos locales y calles de los cascos antiguos.

Para resolverlo se desarrollará **MesaYa**, una aplicación móvil nativa para Android con dos caras:

- **Cliente:** descubrir restaurantes cercanos ordenados por distancia y situados en un mapa, consultar sus cartas con una ficha completa de alérgenos por plato, filtrarlas según su propio perfil de alérgenos y **hacer pedidos desde la mesa** (escaneando su código QR) **o desde casa para recoger**.
- **Restaurante:** con el perfil de hostelería, la misma app recibe esos pedidos **en tiempo real** y ofrece un sistema de **gestión de mesas y comandas**: pedidos simultáneos, estado de preparación de cada uno, disponibilidad de los platos y división de la cuenta entre los comensales.

Las cartas de los restaurantes que el usuario ha **visitado o marcado como favoritos** se guardan en el dispositivo para consultarlas sin conexión y se sincronizan con la nube cuando hay cobertura.

La aplicación aprovecha las capacidades del terminal:

| Capacidad | Uso en MesaYa |
|---|---|
| 📷 Cámara | Leer el código QR del restaurante y el de cada mesa |
| 📍 GPS y 🗺️ mapas | Calcular distancias, mostrar el mapa y trazar la ruta en Google Maps |
| 📳 Acelerómetro y vibración | Sugerir un plato compatible al agitar el móvil y avisar al personal de cada comanda nueva |
| 👆 Biometría | Proteger el acceso a la parte del restaurante |
| ⛅ Open-Meteo | Recomendar terraza o salón según el tiempo actual |

Como complemento, se desplegará en **Vercel** un panel web de administrador para gestionar la carta desde un ordenador o una tableta.

Frente a plataformas generalistas como TheFork, Google Maps o TripAdvisor, con poca cobertura en pequeños municipios y que no gestionan los pedidos del local; frente a las plataformas de reparto, que cobran comisiones elevadas al hostelero; o frente a los QR que solo abren un PDF sin filtrado ni pedido, MesaYa aporta **proximidad, información fiable de alérgenos, pedido directo sin intermediarios y autogestión** por parte del hostelero.

### Perfiles de usuario

| Perfil | Qué puede hacer |
|---|---|
| **Invitado** | Explorar restaurantes, ver el mapa y la ruta, consultar cartas con filtros de alérgenos, leer reseñas, escanear el QR de una mesa y pedir en mesa, sin registrarse. |
| **Usuario registrado** | Lo anterior y, además, guardar su perfil de alérgenos, marcar favoritos, publicar reseñas del restaurante, pedir para recoger y consultar su historial. |
| **Administrador de hostelería** | Tras iniciar sesión y validar su huella: gestionar la carta y la disponibilidad de los platos, recibir comandas, controlar las mesas y dividir las cuentas. |

Dentro del perfil de hostelería, el **titular** del restaurante puede **dar y revocar el acceso a los gestores** de su local; los **gestores** trabajan con la carta, las comandas y las mesas, sin poder modificar los accesos.

---

## 2. Objetivos

### 2.1. Objetivo general

Desarrollar una aplicación móvil Android que permita a los clientes descubrir restaurantes cercanos, consultar sus cartas con información y filtros de alérgenos (también sin conexión en los locales visitados o favoritos) y hacer pedidos desde la mesa o para recoger; y a los restaurantes recibir esos pedidos en tiempo real y gestionar sus mesas, comandas y carta desde el propio teléfono o desde un panel web de administrador.

### 2.2. Objetivos específicos

1. Implementar la **autenticación y el control de acceso** para tres roles (invitado, usuario registrado y administrador de hostelería), con validación biométrica para entrar en la parte del restaurante.
2. Desarrollar el **catálogo de restaurantes** ordenado por distancia real mediante GPS y un **mapa** con los locales cercanos y la opción «Cómo llegar», que abre la ruta en Google Maps.
3. Desarrollar la **carta** agrupada por categorías con una **ficha de alérgenos** por plato (los 14 alérgenos de declaración obligatoria del Reglamento (UE) 1169/2011, ingredientes y trazas), filtrado dinámico y un **perfil de alérgenos** del usuario que oculta o señala los platos incompatibles.
4. Integrar los **sensores** del dispositivo: escáner de códigos QR del restaurante y de cada mesa, sugerencia de un plato compatible al agitar el terminal y aviso por vibración de las comandas nuevas.
5. Integrar el servicio meteorológico **Open-Meteo** para recomendar terraza o salón según el tiempo actual.
6. Permitir al cliente hacer **pedidos desde la mesa** (tras escanear su QR) **o desde casa para recoger**, con aviso de alérgenos antes de enviarlos, y seguir su estado en tiempo real.
7. Desarrollar la **gestión de comandas y mesas** del restaurante: recepción de pedidos en tiempo real, varios pedidos simultáneos por mesa, estados de preparación, platos agotados y **división de la cuenta** entre los comensales.
8. Implementar la persistencia local en SQLite y la sincronización con Supabase **solo de los restaurantes visitados y favoritos**, incluyendo favoritos, reseñas del restaurante y borrado lógico.
9. Desarrollar el **panel de gestión móvil** para crear, editar y dar de baja platos y actualizar los datos del restaurante.
10. Permitir al titular **dar acceso a gestores** mediante su correo electrónico, consultar quién lo tiene y **revocarlo**, con verificación del permiso en el servidor.
11. Desarrollar y desplegar en Vercel el **panel web de administrador** para gestionar la carta, los datos del restaurante y los accesos de sus gestores.
12. *(MEJORA)* Exportar en un documento imprimible los **códigos QR del restaurante y de todas sus mesas**.

### 2.3. Requisitos no funcionales

| Tipo | Requisito |
|---|---|
| **Seguridad** | Credenciales gestionadas por Supabase Auth y control de acceso por rol en el servidor con Row Level Security (RLS). Solo el personal activo de un restaurante ve y cambia sus comandas y mesas. La revocación de un gestor es inmediata y sus cambios pendientes se rechazan. |
| **Tiempo real y concurrencia** | Un pedido aparece en los dispositivos del restaurante en menos de 2 s con conexión. Estados y disponibilidad se validan en el servidor: varios pedidos simultáneos de una mesa no se pisan y no se puede pedir un plato agotado. |
| **Rendimiento y disponibilidad** | Lecturas locales desde SQLite en menos de 300 ms. La descarga sin conexión se limita a las cartas visitadas y favoritas. Los pedidos requieren conexión: sin red se conserva el carrito y se avisa. Avisos controlados si falta algún sensor. |
| **Usabilidad y accesibilidad** | Android 7.0 (API 24) o superior, también en tabletas para barra o cocina. Alérgenos con icono **y** texto (no solo color), buen contraste y controles de al menos 48 dp (WCAG). Panel web adaptable. |
| **Mantenibilidad** | Arquitectura MVVM estricta con inyección de dependencias e interfaces, bajo control de versiones con Git. |
| **Protección de datos** | Solo se guardan correo, nombre, perfil de alérgenos, reseñas e historial de pedidos. El perfil de alérgenos es un dato de salud: solo se guarda si el usuario lo activa y puede borrarlo. Eliminación de cuenta conforme al RGPD. |

---

## 3. Marco teórico-metodológico

### 3.1. Disciplinas involucradas

- **Programación multimedia y dispositivos móviles:** interfaz nativa y acceso al hardware (cámara, GPS, mapas, acelerómetro, vibración y biometría).
- **Desarrollo de interfaces:** vistas declarativas en XAML con el patrón MVVM, adaptadas a móvil y tableta, e interfaces web adaptables con React.
- **Acceso a datos:** persistencia relacional embebida en SQLite y sincronización diferida con servicios remotos.
- **Bases de datos:** diseño relacional en PostgreSQL con seguridad a nivel de fila (RLS) y transacciones para los pedidos concurrentes.
- **Programación de servicios y procesos:** ejecución asíncrona, consumo de APIs REST, suscripción a eventos en tiempo real por WebSocket y control de la conectividad.
- **Seguridad informática y geolocalización:** autenticación con tokens JWT, autorización por perfiles y cálculo de distancias entre coordenadas (fórmula de Haversine).

### 3.2. Arquitectura y modelo de datos

La solución sigue una arquitectura **cliente-servidor** con patrón **Model-View-ViewModel (MVVM)** en la app móvil: las vistas XAML se enlazan solo a los ViewModels, que usan servicios desacoplados por interfaz. La app combina dos modos de trabajo:

- **Consulta *offline-first*:** el listado de restaurantes guarda en SQLite solo datos ligeros (nombre, localidad, coordenadas y valoración media). La carta completa se descarga cuando el usuario la abre o escanea su QR (*visitado*) o lo marca como *favorito*, y solo esas cartas se mantienen actualizadas comparando `UpdatedAt`. Así, el volumen de datos y el coste de sincronizar **no crecen con el número de negocios** suscritos. Las cartas visitadas que no se abren en 30 días se borran del dispositivo.
- **Pedidos y comandas en línea:** pedidos, estados y disponibilidad de platos se leen y escriben directamente en Supabase. Los dispositivos del restaurante y del cliente se suscriben a los cambios con **Supabase Realtime**, de modo que cada pedido llega al instante a cocina y cada cambio de estado llega al instante al cliente.

El panel web de Vercel trabaja en línea contra el mismo backend.

#### Esquema de arquitectura

```mermaid
flowchart TB
    subgraph APP["📱 App Android · .NET MAUI (MVVM) · móvil y tableta"]
        direction TB
        V["Vistas XAML<br/>Cliente: restaurantes, mapa, carta, pedido<br/>Restaurante: comandas, mesas, carta"]
        VM["ViewModels"]
        SRV["Servicios por interfaz<br/>datos · sincronización · pedidos · cuenta · sensores · clima"]
        DB[("💾 SQLite<br/>listado ligero + cartas visitadas y favoritas")]
        HW["Hardware: 📷 QR · 📍 GPS · 🗺️ Mapas · 📳 Acelerómetro y vibración · 👆 Biometría"]
        V --> VM --> SRV --> DB
        SRV --- HW
    end

    subgraph WEB["▲ Vercel · Panel de administrador"]
        NX["Next.js + TypeScript<br/>supabase-js"]
        CARTA["🍽️ Carta, alérgenos y datos del local"]
        ACC["🔑 Accesos de gestores (titular)"]
        NX --- CARTA
        NX --- ACC
    end

    subgraph SB["☁️ Supabase (Backend-as-a-Service)"]
        AUTH["🔐 Auth · JWT"]
        RLS["🛡️ Row Level Security"]
        PG[("🗄️ PostgreSQL · PostgREST")]
        RT["⚡ Realtime<br/>pedidos, estados, platos agotados"]
    end

    METEO["⛅ Open-Meteo<br/>terraza o salón"]
    MAPS["🗺️ Google Maps<br/>mapa y ruta"]

    SRV <-- "Sincronización de visitados y favoritos (HTTPS)" --> PG
    SRV <-- "Pedidos y estados (WebSocket)" --> RT
    SRV -- HTTPS --> METEO
    SRV -- "Cómo llegar" --> MAPS
    NX -- HTTPS --> PG
```

#### Entidades principales

| Entidad | Descripción |
|---|---|
| `Restaurante` | Datos del local, coordenadas, terraza y valoración media |
| `Categoria` | Entrantes, carnes, pescados, postres y bebidas |
| `Plato` | Nombre, descripción, ingredientes, precio y disponibilidad (agotado) |
| `Alergeno` / `PlatoAlergeno` | Los 14 alérgenos oficiales y si el plato los **contiene** o tiene **trazas** |
| `PerfilAlergeno` | Alérgenos que el usuario quiere evitar |
| `Mesa` | Número, zona (salón o terraza), capacidad, estado y código QR |
| `Cuenta` | Cuenta abierta de una mesa: reúne sus pedidos, modo de división y cobro |
| `Pedido` / `LineaPedido` | Pedido en mesa o para recoger, su estado y sus platos (con el comensal asignado al dividir) |
| `Favorito` / `Resena` | Favoritos y reseñas del restaurante (puntuación y comentario) |
| `UsuarioPerfil` / `GestorRestaurante` | Usuario y su permiso en un restaurante (titular o gestor, activo o revocado, fechas) |

Las entidades sincronizables incluyen `UpdatedAt`, la bandera local `IsSynced` y el borrado lógico `Eliminado`.

**Integraciones externas:** [Supabase](https://supabase.com) (PostgreSQL, Auth, RLS y Realtime), [Google Maps](https://developers.google.com/maps) (mapa y ruta), [Vercel](https://vercel.com) (panel web) y la API pública [Open-Meteo](https://open-meteo.com) (sin clave).

#### Flujo de un pedido en mesa

```mermaid
sequenceDiagram
    actor C as Cliente
    participant A as App (cliente)
    participant S as Supabase
    participant R as App (restaurante)
    C->>A: Escanea el QR de la mesa
    A->>A: Abre la carta de esa mesa
    C->>A: Añade platos al carrito
    A-->>C: Aviso si un plato tiene un alérgeno de su perfil
    C->>A: Enviar pedido
    A->>S: crear_pedido (comprueba mesa, precios y platos disponibles)
    S-->>R: Realtime: pedido nuevo (vibración)
    R->>S: Recibido → En preparación → Listo → Servido
    S-->>A: Realtime: cambio de estado
    C->>A: Pedir la cuenta
    R->>S: Dividir (a partes iguales o por platos) y cobrar
    S-->>R: Mesa libre
```

Los pedidos **para recoger** siguen el mismo flujo, con nombre del cliente y hora de recogida en lugar de mesa. En cuanto a los **accesos**, el titular introduce el correo de un usuario registrado para darle acceso como gestor y puede revocarlo en cualquier momento; el registro se conserva como historial y RLS bloquea sus cambios.

Los códigos QR siguen este formato:

```text
mesaya://r/{restauranteId}                 → abre la carta del restaurante
mesaya://r/{restauranteId}/m/{tokenMesa}   → abre la carta asociada a una mesa para pedir
```

### 3.3. Prototipos de interfaz

Pantallas principales de la app móvil para cada perfil:

| Perfil | Pantalla | Contenido |
|---|---|---|
| Todos | `LoginPage` | Entrar como invitado, iniciar sesión, registrarse y «Acceso Hostelería (huella)» |
| Cliente | `RestaurantesPage` | Lista por cercanía GPS con valoración, estado Online/Offline y botón del escáner QR |
| Cliente | `MapaPage` | Mapa con los restaurantes cercanos; tarjeta con distancia, reseñas, «Cómo llegar» y «Ver carta» |
| Cliente | `CartaDetallePage` | Clima (terraza/salón), filtros de alérgenos, platos por categoría con iconos de alérgenos y platos agotados |
| Cliente | `PedidoPage` | Carrito de la mesa, avisos de alérgenos, total, «Enviar pedido» y seguimiento del estado |
| Restaurante | `ComandasPage` | Comandas en tiempo real con su estado y botones Aceptar / En preparación / Listo |
| Restaurante | `MesasPage` | Mesas de salón y terraza (libre, ocupada, cuenta pedida) y división de la cuenta |
| Restaurante | `AdminGestionPage` | Gestión de la carta con interruptor Disponible / Agotado |

### 3.4. Metodología

1. **Análisis:** requisitos funcionales y no funcionales, actores y casos de uso.
2. **Diseño:** modelo entidad-relación dual (SQLite y PostgreSQL), capas MVVM y prototipos del cliente, del restaurante y del panel web.
3. **Desarrollo iterativo:** módulos por prioridad (persistencia, autenticación y roles, catálogo GPS y mapa, carta y alérgenos, sincronización, sensores, favoritos y reseñas, panel de gestión, pedidos, comandas en tiempo real, mesas y cuenta, accesos y panel web), seguidos con un diagrama de Gantt.
4. **Pruebas:** pruebas unitarias con xUnit (sincronización, pedidos y división de la cuenta), pruebas funcionales en dispositivos Android por rol, una prueba de pedidos simultáneos con dos móviles en la misma mesa y comprobación en el panel web de que un gestor revocado pierde el acceso.
5. **Despliegue:** APK de *release* firmada, panel web en Vercel y entorno productivo en el plan gratuito de Supabase.

**Control de versiones:** repositorio Git en GitHub con una rama estable `main` y ramas `feature/*` por funcionalidad, integradas tras verificar cada incremento. Vercel se conecta al repositorio para desplegar el panel web automáticamente.
