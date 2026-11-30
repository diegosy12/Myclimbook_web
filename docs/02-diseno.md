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

*Semana del 3-dic. Recursos materiales y personales, con cantidades.*

## 6. Presupuesto (CE 2f)

*Semana del 3-dic. Presupuesto desglosado y coherente con los recursos.*

## 7. Financiación (CE 2g)

*Semana del 3-dic. Cuánto dinero hace falta para empezar y de dónde sale.*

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

*Semana del 3-dic.*

## 9. Calidad a controlar (CE 2i)

*Semana del 3-dic. Aspectos de calidad (accesibilidad, rendimiento, seguridad...) con su umbral.*
