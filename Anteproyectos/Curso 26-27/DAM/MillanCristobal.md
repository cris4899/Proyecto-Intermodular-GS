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
4. [Recursos](#4-recursos)
5. [Presupuesto](#5-presupuesto)
6. [Bibliografía](#6-bibliografía)
7. [Cambios tras la evaluación del anteproyecto](#7-cambios-tras-la-evaluación-del-anteproyecto)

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

---

## 4. Recursos

### 4.1. Planificación temporal

El proyecto se desarrollará de forma individual entre el **16 de noviembre de 2026** y el **6 de mayo de 2027**, con 1 a 2 horas diarias de lunes a viernes y 1 día laborable de holgura hasta la entrega final del **7 de mayo de 2027**. Para incorporar los pedidos y la gestión de mesas sin eliminar funcionalidades, el desarrollo se amplía hasta el 15 de abril y la memoria empieza el 24 de marzo, en paralelo con los últimos módulos.

| Fase del proyecto | Periodo previsto | Días lab. | Peso |
|---|---|---:|---:|
| Análisis y diseño | 16/11/2026 – 04/12/2026 | 13 | 11 % |
| Desarrollo iterativo | 03/12/2026 – 15/04/2027 | 88 | 76 % |
| Pruebas y corrección | 16/04/2027 – 27/04/2027 (unitarias en paralelo desde enero) | 8 | 7 % |
| Despliegue y documentación | 24/03/2027 – 06/05/2027 (memoria en paralelo; días no solapados) | 7 | 6 % |

**Hitos:** aprobación del anteproyecto (**04/12/2026**), entrega intermedia UT03 (**14/12/2026**) y entrega final y defensa UT04 (**07/05/2027**).

#### Diagrama de Gantt

```mermaid
gantt
    title Planificación de MesaYa (16/11/2026 – 07/05/2027)
    dateFormat YYYY-MM-DD
    axisFormat %d/%m
    tickInterval 1month
    section Análisis y planificación
    2. Análisis de requisitos y SDD :t2, 2026-11-16, 2026-11-19
    3. Diagrama de Gantt y reflexión de ruta crítica :t3, 2026-11-16, 2026-11-18
    4. Redacción del anteproyecto :t4, 2026-11-18, 2026-11-28
    5. Casos de uso y actores :t5, 2026-11-23, 2026-11-26
    Hito Aprobación del anteproyecto :milestone, t6, 2026-12-04, 0d
    section Diseño
    8. Modelo de datos SQLite y script SQL de Supabase :t8, 2026-11-26, 2026-12-01
    9. Prototipos de interfaz de las 6 pantallas :t9, 2026-11-26, 2026-12-02
    10. Estructura MVVM del proyecto y dependencias NuGet :t10, 2026-12-01, 2026-12-03
    section Desarrollo
    12. Entidades, DatabaseContext y datos seed :t12, 2026-12-03, 2026-12-11
    13. Configuración de Supabase (tablas, RLS y Auth) :t13, 2026-12-04, 2026-12-11
    Hito Entrega intermedia (UT03) :milestone, t14, 2026-12-14, 0d
    15. Autenticación y roles (Login, Registro, Invitado) :t15, 2026-12-11, 2026-12-19
    16. Listado de restaurantes ordenado por GPS :t16, 2026-12-21, 2026-12-30
    17. Mapa de restaurantes y ruta con Google Maps :t17, 2026-12-30, 2027-01-05
    18. Carta detallada, ficha de alérgenos y filtros :t18, 2027-01-05, 2027-01-16
    19. Sincronización offline-first de visitados y favoritos :t19, 2027-01-18, 2027-01-28
    20. Recomendación de terraza con Open-Meteo :t20, 2027-01-28, 2027-02-02
    21. Escáner QR de restaurante y de mesa :t21, 2027-02-02, 2027-02-09
    22. Sugerencia de plato al agitar el móvil :t22, 2027-02-09, 2027-02-12
    23. Favoritos y reseñas del restaurante :t23, 2027-02-12, 2027-02-20
    24. Panel de gestión con biometría, CRUD de platos y disponibilidad :t24, 2027-02-22, 2027-03-05
    25. Pedidos del cliente desde la mesa y para recoger :t25, 2027-03-05, 2027-03-16
    26. Recepción de comandas en tiempo real y estados de preparación :t26, 2027-03-16, 2027-03-24
    27. Gestión de mesas y división de la cuenta :t27, 2027-03-24, 2027-04-03
    28. Gestión de accesos de gestores (dar y revocar) :t28, 2027-04-05, 2027-04-07
    29. Panel web de administrador en Vercel :t29, 2027-04-07, 2027-04-13
    30. (MEJORA) Exportación de los códigos QR del restaurante y sus mesas :t30, 2027-04-13, 2027-04-16
    section Pruebas
    32. Pruebas unitarias de servicios (xUnit) :t32, 2027-01-18, 2027-01-30
    33. Pruebas en dispositivo Android por rol :t33, 2027-04-16, 2027-04-24
    34. Corrección de errores :t34, 2027-04-20, 2027-04-28
    section Despliegue y documentación
    36. Generación de la APK de release firmada :t36, 2027-04-28, 2027-04-30
    37. Redacción de la memoria del proyecto :t37, 2027-03-24, 2027-04-30
    38. Presentación y ensayo de la defensa :t38, 2027-04-30, 2027-05-07
    Hito Entrega final (UT04) :milestone, t39, 2027-05-07, 0d
```

| ID | Tarea | Inicio | Fin | Días |
|---:|---|---|---|---:|
| | **Fase 1 · Análisis y planificación** | | | |
| 2 | Análisis de requisitos y SDD | 16/11/2026 | 18/11/2026 | 3 |
| 3 | Diagrama de Gantt y reflexión de ruta crítica | 16/11/2026 | 17/11/2026 | 2 |
| 4 | Redacción del anteproyecto | 18/11/2026 | 27/11/2026 | 8 |
| 5 | Casos de uso y actores | 23/11/2026 | 25/11/2026 | 3 |
| 6 | HITO: Aprobación del anteproyecto | 04/12/2026 | 04/12/2026 | 0 |
| | **Fase 2 · Diseño** | | | |
| 8 | Modelo de datos SQLite y script SQL de Supabase | 26/11/2026 | 30/11/2026 | 3 |
| 9 | Prototipos de interfaz de las 6 pantallas | 26/11/2026 | 01/12/2026 | 4 |
| 10 | Estructura MVVM del proyecto y dependencias NuGet | 01/12/2026 | 02/12/2026 | 2 |
| | **Fase 3 · Desarrollo** | | | |
| 12 | Entidades, DatabaseContext y datos seed | 03/12/2026 | 10/12/2026 | 4 |
| 13 | Configuración de Supabase (tablas, RLS y Auth) | 04/12/2026 | 10/12/2026 | 3 |
| 14 | HITO: Entrega intermedia (UT03) | 14/12/2026 | 14/12/2026 | 0 |
| 15 | Autenticación y roles (Login, Registro, Invitado) | 11/12/2026 | 18/12/2026 | 6 |
| 16 | Listado de restaurantes ordenado por GPS | 21/12/2026 | 29/12/2026 | 6 |
| 17 | Mapa de restaurantes y ruta con Google Maps | 30/12/2026 | 04/01/2027 | 3 |
| 18 | Carta detallada, ficha de alérgenos y filtros | 05/01/2027 | 15/01/2027 | 8 |
| 19 | Sincronización offline-first de visitados y favoritos | 18/01/2027 | 27/01/2027 | 8 |
| 20 | Recomendación de terraza con Open-Meteo | 28/01/2027 | 01/02/2027 | 3 |
| 21 | Escáner QR de restaurante y de mesa | 02/02/2027 | 08/02/2027 | 5 |
| 22 | Sugerencia de plato al agitar el móvil | 09/02/2027 | 11/02/2027 | 3 |
| 23 | Favoritos y reseñas del restaurante | 12/02/2027 | 19/02/2027 | 6 |
| 24 | Panel de gestión con biometría, CRUD de platos y disponibilidad | 22/02/2027 | 04/03/2027 | 8 |
| 25 | Pedidos del cliente desde la mesa y para recoger | 05/03/2027 | 15/03/2027 | 7 |
| 26 | Recepción de comandas en tiempo real y estados de preparación | 16/03/2027 | 23/03/2027 | 6 |
| 27 | Gestión de mesas y división de la cuenta | 24/03/2027 | 02/04/2027 | 6 |
| 28 | Gestión de accesos de gestores (dar y revocar) | 05/04/2027 | 06/04/2027 | 2 |
| 29 | Panel web de administrador en Vercel | 07/04/2027 | 12/04/2027 | 4 |
| 30 | (MEJORA) Exportación de los códigos QR del restaurante y sus mesas | 13/04/2027 | 15/04/2027 | 3 |
| | **Fase 4 · Pruebas** | | | |
| 32 | Pruebas unitarias de servicios (xUnit) | 18/01/2027 | 29/01/2027 | 10 |
| 33 | Pruebas en dispositivo Android por rol | 16/04/2027 | 23/04/2027 | 6 |
| 34 | Corrección de errores | 20/04/2027 | 27/04/2027 | 6 |
| | **Fase 5 · Despliegue y documentación** | | | |
| 36 | Generación de la APK de release firmada | 28/04/2027 | 29/04/2027 | 2 |
| 37 | Redacción de la memoria del proyecto | 24/03/2027 | 29/04/2027 | 25 |
| 38 | Presentación y ensayo de la defensa | 30/04/2027 | 06/05/2027 | 5 |
| 39 | HITO: Entrega final (UT04) | 07/05/2027 | 07/05/2027 | 0 |

### 4.2. Tecnologías

| Capa | Tecnología |
|---|---|
| App móvil | .NET MAUI (.NET 10), C# y XAML, `CommunityToolkit.Mvvm` y `CommunityToolkit.Maui` |
| Panel web | Next.js (React y TypeScript) con `supabase-js`, desplegado en Vercel |
| Backend | Supabase (PostgREST, Auth, Row Level Security y Realtime) con el cliente oficial para C# |
| Bases de datos | SQLite con `sqlite-net-pcl` en el móvil y PostgreSQL en la nube |
| Mapas | `Microsoft.Maui.Controls.Maps` y la API `Map` de .NET MAUI para abrir la ruta en Google Maps |
| QR | `ZXing.Net.Maui` para leer (alternativa: `BarcodeScanning.Native.Maui`) y `QRCoder` para generar los de las mesas |
| Biometría | `Plugin.Maui.Biometric` |
| Sensores y clima | APIs nativas de .NET MAUI (GPS, acelerómetro y vibración) y API REST de Open-Meteo |

### 4.3. Entorno de desarrollo

- Ordenador con Windows 11 e IDE **Visual Studio 2026** con la carga de trabajo .NET MAUI.
- **Visual Studio Code** y Node.js para el panel web.
- Emulador Android y **dos móviles Android físicos** (uno como cliente y otro como restaurante) para los sensores y los pedidos en tiempo real.
- Consolas web de Supabase, Vercel y Google Cloud (clave de Maps) y DB Browser for SQLite.
- Git y GitHub para el control de versiones y Online Gantt para la planificación.

### 4.4. Datos de prueba

Al arrancar por primera vez, un *seeder* cargará **6 restaurantes ficticios** con coordenadas reales de Baena, Castro del Río, Montilla y Lucena, **5 categorías** y **30 platos** con sus alérgenos, ingredientes y trazas. En Supabase habrá además **8 mesas por restaurante** (salón y terraza) con su QR, pedidos de ejemplo en distintos estados y reseñas, y cuentas de cliente, titular y gestor para probar pedidos y accesos. Todas las cuentas serán ficticias, sin datos personales reales.

---

## 5. Presupuesto

### 5.1. Presupuesto académico

- **Coste durante el curso: 0 €.** Herramientas gratuitas o con licencia académica (.NET, Visual Studio Community, GitHub, Online Gantt), plan gratuito de Supabase (incluye Realtime), plan Hobby de Vercel, Open-Meteo sin clave y el SDK de Google Maps para Android, sin coste por uso aunque requiere una clave de API.
- **Estimación en producción real: entre 260 € y 650 € al año:**

| Concepto | Coste aproximado |
|---|---|
| Licencia de Google Play | 25 € (pago único) |
| Vercel Pro (uso comercial) | ~20 $/mes por usuario |
| Supabase Pro (si se supera la cuota gratuita o las conexiones de Realtime) | ~25 $/mes |
| Dominio propio | ~15 €/año |
| Open-Meteo comercial (uso intensivo) | Según plan |
| Tableta Android para barra o cocina | Desde ~120 € (a cargo de cada restaurante) |

### 5.2. Alcance esperado

- **Producto mínimo viable (objetivos 1 a 11):** autenticación con tres roles y biometría, listado por cercanía con mapa y ruta, carta con ficha, filtros y perfil de alérgenos, consulta sin conexión de visitados y favoritos, lector QR de restaurante y de mesa, sugerencia al agitar, recomendación meteorológica, favoritos y reseñas, pedidos en mesa y para recoger, comandas en tiempo real, mesas, platos agotados y división de la cuenta, panel de gestión móvil, accesos de gestores y panel web en Vercel.
- **Mejora prevista (objetivo 12):** exportación imprimible de los QR del restaurante y de sus mesas.
- **Escalabilidad futura:** pago online en la app, reparto a domicilio, reservas de mesa, notificaciones *push*, fotos de platos en Supabase Storage, versión para iOS y expansión a otras comarcas.

---

## 6. Bibliografía

- [.NET MAUI](https://learn.microsoft.com/dotnet/maui/) — documentación oficial del framework, sensores y mapas.
- [C#](https://learn.microsoft.com/dotnet/csharp/) — guía de referencia del lenguaje.
- [.NET Community Toolkit](https://learn.microsoft.com/dotnet/communitytoolkit/) — librerías MVVM y componentes para MAUI.
- [sqlite-net-pcl](https://github.com/praeclarum/sqlite-net) — ORM ligero para SQLite en .NET.
- [Supabase](https://supabase.com/docs) — PostgreSQL, Auth, RLS, Realtime y SDK.
- [Google Maps Platform](https://developers.google.com/maps/documentation) — SDK de mapas para Android y rutas.
- [Vercel](https://vercel.com/docs) — despliegue y alojamiento web.
- [Next.js](https://nextjs.org/docs) — framework web basado en React.
- [ZXing.Net.Maui](https://github.com/Redth/ZXing.Net.Maui) — lectura de códigos QR en .NET MAUI.
- [BarcodeScanning.Native.Maui](https://github.com/afriscic/BarcodeScanning.Native.Maui) — alternativa nativa de lectura QR.
- [QRCoder](https://github.com/codebude/QRCoder) — generación de códigos QR en .NET.
- [Plugin.Maui.Biometric](https://github.com/FreakyAli/Plugin.Maui.Biometric) — autenticación biométrica.
- [Open-Meteo](https://open-meteo.com/en/docs) — API meteorológica abierta.
- [xUnit](https://xunit.net/) — pruebas unitarias en .NET.
- [Git y GitHub](https://docs.github.com/) — control de versiones distribuido.
- [Reglamento (UE) 1169/2011](https://eur-lex.europa.eu/eli/reg/2011/1169/oj) — información alimentaria al consumidor (14 alérgenos).
- [RGPD](https://eur-lex.europa.eu/eli/reg/2016/679/oj) — Reglamento General de Protección de Datos.
- [WCAG 2.2](https://www.w3.org/TR/WCAG22/) — pautas de accesibilidad.

---

## 7. Cambios tras la evaluación del anteproyecto

| Observación del profesorado | Cambio introducido |
|---|---|
| Eliminar la brújula y sustituirla por mapas | Se elimina el radar con brújula. Se añade un mapa de restaurantes cercanos con «Cómo llegar» en Google Maps (objetivo 2). |
| Dar más importancia a la información y al filtrado de alérgenos | Ficha de alérgenos por plato con los 14 oficiales, ingredientes y trazas, y perfil de alérgenos que filtra la carta y avisa al pedir (objetivo 3). |
| Pedidos desde la mesa o desde casa que lleguen en tiempo real al restaurante | Pedidos en mesa por QR y para recoger, recibidos con Supabase Realtime en la parte del restaurante; el cliente sigue el estado (objetivo 6). |
| Gestión de mesas y comandas: pedidos simultáneos, estados, disponibilidad y división de la cuenta | Módulo de comandas por estados, varias comandas por mesa, platos agotados y cuenta dividida a partes iguales o por platos (objetivo 7). |
| Limitar la descarga *offline* a los restaurantes visitados o favoritos | Solo se descargan y sincronizan las cartas visitadas y favoritas; del resto, un listado ligero (objetivo 8). |
| Opción de poner una reseña al bar | Las valoraciones pasan a ser reseñas del restaurante, visibles en su ficha y en el mapa (objetivo 8). |
