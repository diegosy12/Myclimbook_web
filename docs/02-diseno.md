# 02 · Diseño de mi proyecto (RA2)

> **Plantilla.** Se entrega con **H2, el 21-ene-2027**. La rellenas en dos semanas: apartados **1 a 4** y el **contexto** del 8 (26-nov a 3-dic), y el resto (3 a 10-dic).
> Cómo se hace: guía **H2-A** del repositorio del curso.
> Tu repositorio es público: no escribas claves ni datos personales.

## 1. Información recopilada (CE 2a)

| Tema | Qué he averiguado | Enlace | Fecha de acceso | Estado (`leído` / `sin leer`) |
|---|---|---|---|---|
| Editor de marcadores en web (Canvas) | El elemento `<canvas>` es un mapa de bits: no guarda información de los objetos dibujados y su contenido no se expone a las herramientas de accesibilidad como el HTML semántico. Los píxeles no escalan y se ven borrosos al ampliar. | [MDN · Canvas API](https://developer.mozilla.org/en-US/docs/Web/API/Canvas_API) | 2026-11-30 | `leído` |
| Editor de marcadores en web (SVG) | SVG es un lenguaje de marcado basado en XML para gráficos vectoriales 2D: se renderiza nítido a cualquier tamaño, es texto indexable y sus formas son nodos que funcionan con CSS, DOM y JavaScript (se pueden pulsar y mover). | [MDN · SVG](https://developer.mozilla.org/en-US/docs/Web/SVG) | 2026-11-30 | `leído` |
| Backend web sobre Firebase (Admin SDK) | El Admin SDK son librerías de servidor para entornos privilegiados; hay versión Java (Java 8+), se añade por Maven como `com.google.firebase:firebase-admin`, permite verificar tokens de Auth y acceder a Firestore y Cloud Storage con credenciales de cuenta de servicio. | [Firebase · Set up the Admin SDK](https://firebase.google.com/docs/admin/setup) | 2026-11-30 | `leído` |
| Backend web sobre Firebase (Firestore servidor) | Firestore ofrece librerías de servidor (Java entre ellas) con acceso completo a la base de datos; al usarlas se recomienda modo **Production** en las reglas, que deniega lecturas y escrituras desde clientes web y móvil; los datos se guardan en colecciones de documentos. | [Firebase · Firestore quickstart](https://firebase.google.com/docs/firestore/quickstart) | 2026-11-30 | `leído` |

> **Nota sobre el estado `leído`:** estas cuatro páginas se abrieron y su contenido se leyó el 2026-11-30 a través del agente OpenCode (ver `asistenciaIA/bitacora.md`). Antes de entregar, **relánzalas y confírmalas tú**, porque el estado `leído` del criterio 2a se refiere a tu lectura.

## 2. Viabilidad técnica (CE 2b)

**Decisión:** cómo implementar el **editor de marcadores** sobre la foto de un muro (RF-02), la funcionalidad más compleja y la que diferencia a Myclimbook (apartado 5 de `01b-sota.md`).

| Criterio | Alternativa A: SVG (nodos en el DOM) | Alternativa B: Canvas (pintado en bitmap) |
|---|---|---|
| ¿La sé usar o la veo en el ciclo? | Sí: es XML/HTML con eventos y CSS del módulo 0612 | Sí, pero la interacción (hit-testing) se programa a mano |
| Coste | Ninguno: nativo del navegador | Ninguno: nativo del navegador |
| ¿Cubre mis requisitos? | Sí: RF-02 (pulsar, arrastrar y borrar cada marcador), RNF-03 (nítido de 360 a 412 px, es vectorial) y accesible (cada marcador puede llevar `role` y `aria-label`) | Cubre RF-02, pero exige recalcular coordenadas al escalar y da poco margen de accesibilidad |
| Principal riesgo | Rendimiento con **muchísimos** nodos (no es mi caso: decenas de marcadores por ruta) | Más código para selección, arrastre y zoom; píxeles borrosos al ampliar (MDN) |

**Decisión y motivo:** elijo **SVG**. El editor de rutas necesita seleccionar, mover y borrar marcadores y ser accesible y nítido en móvil; al ser cada marcador un nodo del DOM, los eventos y el CSS resuelven esa interacción sin recalcular píxeles. **Lo que pierdo:** el mejor rendimiento de Canvas con miles de puntos o animación por fotograma, que no necesito al tratarse de decenas de marcadores por ruta.

> Esta decisión la propuso el agente al comparar las fuentes; la **adopción y el motivo son del alumno** y quedan anotados en `asistenciaIA/bitacora.md`.

## 3. Partes del proyecto (CE 2c)

| Parte | Qué contiene | Requisitos que cubre |
|---|---|---|
| Autenticación | Registro, inicio de sesión, recuperación de contraseña y sesión con Firebase Authentication | RF-01 (apoya RNF-02) |
| Muros y rutas (spraywall) | Crear un muro con foto, **editor de marcadores en SVG**, listado y detalle de rutas con grado | RF-02 (apoya RNF-03, RNF-04) |
| Sectores de roca | Crear sector con ubicación y parking (enlace a Google Maps), vías deportivas y búlders con grado y descripción | RF-03 |
| Interacción | Comentarios y valoraciones de 1 a 5 estrellas en muros, sectores y vías | RF-04 |
| Progreso y perfil | Marcar rutas como completadas, estadísticas y nivel máximo del usuario | RF-05 |

Ningún `RF-01` a `RF-05` queda sin parte.

## 4. Objetivos y alcance (CE 2d)

| Objetivo | Cómo se mide |
|---|---|
| OBJ-01 Permitir a un escalador gestionar muros con rutas marcadas sobre fotos | Un usuario registrado crea un muro, sube una foto, coloca una ruta y la ve publicada (CA-RF-02) |
| OBJ-02 Permitir documentar sectores de roca con vías y búlders | Un usuario crea un sector con al menos una vía o un búlder y lo consulta desde la web (CA-RF-03) |
| OBJ-03 Registrar la actividad y el progreso de la comunidad | Tras marcar una ruta como completada, el perfil muestra el recuento actualizado (CA-RF-05) |
| OBJ-04 Permitir descubrir muros y sectores publicados por otros escaladores | Un visitante consulta el listado público y abre la ficha de un contenido de otro usuario |

| Entra en el proyecto | No entra (y por qué) |
|---|---|
| Autenticación con Firebase (RF-01) | Migrar a MySQL/PostgreSQL: no hay necesidad funcional demostrada y hay riesgo sobre los datos ya en producción (REST-03) |
| Muros con rutas y editor de marcadores en SVG (RF-02) | Sectores 3D con Sketchfab: marcado «no imprescindible» en el documento de inicio y fuera del MVP del 31-mar |
| Sectores de roca con vías y búlders (RF-03) | Verificación automática de imágenes con IA: alta complejidad y no cubre ningún RF del MVP (ROADMAP post-MVP) |
| Comentarios y valoraciones (RF-04) | Suscripción premium y publicidad: fuera del alcance del TFG (ROADMAP post-TFG) |
| Progreso y perfil (RF-05) | Exportación offline / PWA: fuera del MVP (ROADMAP post-TFG) |
| Imágenes en Cloud Storage (RNF-04) y responsive 360-412 px (RNF-03) | Reescribir la app Android: la web coexiste con ella, no la sustituye en este TFG |

## 5. Recursos (CE 2e)

| Recurso | Tipo | Cantidad | Para qué parte |
|---|---|---|---|
| Desarrollo (programación, pruebas, despliegue) | Personal | 150 horas | Todas |
| Tutoría y revisión de entregables | Personal | 10 horas | Análisis, diseño y despliegue |
| Equipo informático (portátil propio) | Material | 1 | Todas |
| Software base (JDK, Spring Boot, VS Code, Git, Nginx, Let's Encrypt) | Material | 1 | Backend, frontend y despliegue |
| Servicios Firebase: Authentication, Firestore y Storage (plan Spark) | Material | 1 proyecto | Autenticación, datos, muros y rutas |
| Dominio `myclimbook.com` | Material | 1 | Despliegue |
| Alojamiento VPS | Material | 3 meses | Despliegue y pruebas en producción |

## 6. Presupuesto (CE 2f)

| Concepto | Cantidad | Precio por unidad | Total | Enlace del precio, fecha y estado |
|---|---|---|---|---|
| Horas de desarrollo | 150 | 10 €/h | 1.500 € | [RD 126/2026 (SMI 2026)](https://www.boe.es/buscar/act.php?id=BOE-A-2026-3815) y [art. 34 ET (jornada 40 h)](https://www.boe.es/buscar/act.php?id=BOE-A-2015-11430) · 2026-12-03 · `leído` (ancla el suelo; el €/h lo fija el alumno) |
| Tutoría y acompañamiento | 10 | 0 €/h | 0 € | Dedicación del centro educativo, no se factura |
| Equipo informático | 1 | 0 € | 0 € | Ya disponible, no hay compra |
| Software base | 1 | 0 € | 0 € | Libre/gratuito |
| Servicios Firebase (plan Spark) | 1 mes | 0 € | 0 € | [firebase.com/pricing](https://firebase.google.com/pricing) · 2026-12-03 · `leído` |
| Dominio `myclimbook.com` | 1 | 0 € | 0 € | [documento de inicio](00-documentoInicio.md), ya registrado |
| Alojamiento VPS | 3 meses | 5,49 €/mes | 16,47 € | [hetzner.com/cloud](https://www.hetzner.com/cloud/) · 2026-12-03 · `leído` (excl. IVA) |
| **Total** | | | **1.516,47 €** | Hosting con 21 % IVA: 19,93 € |

## 7. Financiación (CE 2g)

**Dinero necesario para empezar:** 19,93 € (3 meses de VPS con IVA; el dominio está pagado y Firebase va por plan gratuito). El presupuesto total de 1.516,47 € incluye las 150 horas propias de desarrollo (1.500 €), que **no suponen un desembolso** en el TFG.

| Origen del dinero | Cantidad | Condiciones |
|---|---|---|
| Dinero propio (alumno) | 19,93 € | Cubre el VPS en el despliegue. |
| Trabajo propio no remunerado | 1.500 € | Autoempleo del alumno, no es un pago. |
| Ayuda externa posible (referencia) | 0 € | [CHEQUES 2026 del IDEPA/SEKUENS](https://www.idepa.es/documents/20147/76120/1.9.Convocatoria_Cheques_2026.pdf/f58f9ee0-40c7-89d7-cad5-8c1cb334d8a6), servicios TIC de digitalización, **convocatoria cerrada** y sin solicitar. |

La suma de orígenes cubre el dinero a pagar (19,93 €).

## 8. Documentación de diseño (CE 2h)

### 8.1 Contexto: quién usa el sistema y con qué se conecta

```mermaid
flowchart LR
    V["Visitante"] -->|"consulta y busca muros y sectores"| S["Myclimbook Web"]
    U["Usuario escalador"] -->|"crea muros, rutas y sectores; comenta, valora y marca completadas"| S
    S -->|"verifica cuentas y tokens de sesión"| A["Firebase Authentication"]
    A -->|"envía el enlace de recuperación de contraseña"| U
    S -->|"lee y escribe muros, rutas, sectores, vías, búlders, comentarios, valoraciones y progreso"| F["Cloud Firestore"]
    S -->|"sube y sirve las imágenes de muros y sectores"| ST["Firebase Cloud Storage"]
    S -->|"enlace a la ubicación del sector y su parking"| G["Google Maps"]
```

**Cómo leerlo:** el visitante y el usuario escalador usan Myclimbook Web. La aplicación guarda el contenido en Cloud Firestore y las imágenes en Cloud Storage, y delega las cuentas y el correo de recuperación en Firebase Authentication; además ofrece un enlace a la ubicación del sector en Google Maps. No usa pasarela de pagos ni Sketchfab en el MVP.

### 8.2 Partes de la aplicación, datos e interfaz

#### 8.2.1 Partes de la aplicación

```mermaid
flowchart LR
    V["Visitante / Usuario escalador"] --> W["Capa web: Thymeleaf + JS + editor de marcadores SVG"]
    W -->|"peticiones REST (JSON)"| S["Servidor Spring Boot (Java 17)"]
    S -->|"Admin SDK (cuenta de servicio)"| B[("Cloud Firestore")]
    S -->|"subida y descarga de imágenes"| ST[("Cloud Storage")]
    S -->|"verifica tokens y envía el correo de recuperación"| A["Firebase Authentication"]
    W -->|"abre el enlace a la ubicación"| G["Google Maps"]
```

**Cómo leerlo:** el visitante y el usuario usan la capa web, que llama a la API REST del servidor Spring Boot. El servidor lee y escribe en Cloud Firestore, gestiona imágenes en Cloud Storage y valida la sesión con Firebase Authentication (que también envía el correo de recuperación). La web enlaza con Google Maps para la ubicación del sector. Usa los mismos servicios externos que el diagrama de contexto (8.1).

#### 8.2.2 Datos

```mermaid
erDiagram
    USUARIO ||--o{ MURO : crea
    USUARIO ||--o{ SECTOR : crea
    MURO ||--o{ RUTA : agrupa
    RUTA ||--o{ MARCADOR : tiene
    SECTOR ||--o{ VIA_DEPORTIVA : agrupa
    SECTOR ||--o{ BOULDER : agrupa
    VIA_DEPORTIVA ||--o{ MARCADOR : tiene
    BOULDER ||--o{ MARCADOR : tiene
    USUARIO ||--o{ COMENTARIO : escribe
    USUARIO ||--o{ VALORACION : da
    USUARIO ||--o{ PROGRESO : registra
    USUARIO {
        string uid
        string username
        bool isBanned
    }
    MURO {
        string id
        string name
        string imageUrl
    }
    RUTA {
        string id
        string wallId
        string gradeV
    }
    MARCADOR {
        float x
        float y
        string type
    }
    SECTOR {
        string id
        string name
        string locationName
    }
    VIA_DEPORTIVA {
        string id
        string sectorId
        string grade
    }
    BOULDER {
        string id
        string sectorId
        string grade
    }
    COMENTARIO {
        string id
        string contentType
        string contentId
    }
    VALORACION {
        string id
        string contentType
        string contentId
        int stars
    }
    PROGRESO {
        string id
        string contentType
        string contentId
    }
```

**Cómo leerlo:** un `USUARIO` crea `MURO` y `SECTOR`. El muro agrupa `RUTA`; el sector, `VIA_DEPORTIVA` y `BOULDER`. Cada ruta, vía o búlder tiene sus `MARCADOR` (coordenadas sobre la foto). Los `COMENTARIO`, `VALORACION` y `PROGRESO` los escribe un usuario y apuntan al contenido mediante `contentType` y `contentId`. No se guardan datos personales: el correo vive en Firebase Authentication, fuera de Firestore.

#### 8.2.3 Interfaz

| Pantalla | Quién la usa | Qué se ve y qué se puede hacer | Requisitos |
|---|---|---|---|
| Registro / Inicio de sesión | Visitante, usuario | Formulario y botón de acceso | RF-01 |
| Explorar muros | Usuario | Grid de muros y botón «Añadir muro» | RF-02 |
| Editor de marcadores | Usuario | Imagen del muro con marcadores SVG arrastrables | RF-02 (RNF-03) |
| Explorar sectores | Usuario | Lista de sectores con ubicación | RF-03 |
| Ficha de vía / búlder | Usuario | Datos y botón «Añadir vía/búlder» | RF-03 |
| Comentar y valorar | Usuario | Estrellas 1-5 y caja de comentario | RF-04 |
| Perfil y progreso | Usuario | Rutas completadas y estadísticas | RF-05 |

```mermaid
flowchart LR
    L["Registro / Login"] -->|"acceso correcto"| M["Explorar muros"]
    M -->|"añadir muro"| E["Editor de marcadores"]
    E -->|"guardar ruta"| M
    M -->|"ir a sectores"| S["Explorar sectores"]
    S -->|"abrir sector"| F["Ficha vía / búlder"]
    F -->|"añadir vía / búlder"| S
    S -->|"valorar / comentar"| C["Comentar y valorar"]
    C -->|"volver"| S
    M -->|"perfil"| P["Perfil y progreso"]
    P -->|"marcar completada"| P
```

**Cómo leerlo:** el usuario entra desde «Registro / Login». Desde muros pasa al editor de marcadores y a sectores; en cada ficha puede añadir, comentar y valorar, y el perfil acumula el progreso. Lo que muestra cada pantalla existe como dato en 8.2.2 (coherencia).

## 9. Calidad a controlar (CE 2i)

| Aspecto | Umbral | Cómo lo voy a medir |
|---|---|---|
| Rendimiento | La lista de muros carga en menos de 2 s en 10 Mbps | Media de 5 medidas en DevTools (red 10 Mbps) |
| Accesibilidad | Sin desbordamiento horizontal en 360, 390 y 412 px | Comprobación en DevTools en esos tres anchos |
| Seguridad | Ninguna contraseña en texto plano ni en Firestore ni en logs | Revisión del código y del panel de Firebase |
| Privacidad | El correo no se expone en la API de lectura de muros | Revisión de las respuestas del endpoint |
| Usabilidad | Un usuario nuevo crea un muro en menos de 5 pasos | Prueba con 3 personas de la comunidad |

Los tres primeros aspectos salen directamente de los `RNF` del análisis, y los dos últimos son adicionales para el diseño.
