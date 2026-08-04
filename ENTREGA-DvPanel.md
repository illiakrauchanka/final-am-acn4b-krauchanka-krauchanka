# Entrega — Final Aplicaciones Móviles

> Documento para cargar en DvPanel **al menos 24 hs antes** de la instancia de evaluación.

---

## 1. Dato del estudiante

| Campo | Valor |
|---|---|
| **Apellido y nombre** | Krauchanka, Illia |
| **DNI** | *(completar)* |
| **Legajo** | *(completar, si aplica)* |
| **Email institucional** | *(completar)* |
| **Email de contacto** | *(completar)* |
| **Comisión** | AM-ACN4B |
| **Modalidad** | *(individual / equipo de 2)* |

> ⚠️ Si la comisión espera formato "equipo de 2 integrantes", completar también los datos del
> segundo integrante. Caso contrario, dejar constancia de que la entrega es individual.

### Segundo integrante (si aplica)

| Campo | Valor |
|---|---|
| **Apellido y nombre** | *(completar)* |
| **DNI** | *(completar)* |
| **Email** | *(completar)* |

---

## 2. Datos de cursada

| Campo | Valor |
|---|---|
| **Materia** | Aplicaciones Móviles |
| **Carrera** | *(completar: Analista de Sistemas / Diseño Gráfico / etc.)* |
| **Profesor titular** | Sergio Medina |
| **Email del profesor** | sergiod.medina@davinci.edu.ar |
| **Comisión** | AM-ACN4B |
| **Año / Cuatrimestre** | 2026 / 2.° cuatrimestre |
| **Turno** | *(completar: mañana / tarde / noche)* |
| **Sede** | *(completar)* |

---

## 3. Enlace al repositorio

```
https://github.com/illiakrauchanka/final-am-acn4b-krauchanka-krauchanka
```

> El repositorio es **público**, sigue el formato de nombre exigido
> (`final-am-acn4b-krauchanka-krauchanka`) y el usuario `sergiomedinaio` fue invitado como
> colaborador con permisos de escritura.

---

## 4. Enlace al informe

```
https://github.com/illiakrauchanka/final-am-acn4b-krauchanka-krauchanka/blob/main/README.md
```

> El informe es el `README.md` del repositorio. Documenta las 8 pantallas de la app
> (Splash, Welcome, MedicineList, MedicineDetail, Search, Auth, Profile, Scan) con
> funcionalidades y flujo de uso de cada una, e incluye capturas (`docs/screenshots/01..07.png`).

---

## Resumen de la aplicación

- **Nombre:** MedTraveler
- **Descripción:** App de referencia para viajeros que quieren chequear si los
  medicamentos que llevan consigo están prohibidos o restringidos en el país al que viajan.
- **Stack:** Java 11 · AndroidX + Material Components · Firebase Auth + Firestore +
  Realtime Database (REST vía OkHttp) · Room (caché) · Glide (imágenes URL) ·
  ML Kit Text Recognition (OCR on-device) · OpenFDA drug-label API.
- **SDKs:** minSdk 24 · targetSdk 36 · compileSdk 36
- **Localización:** 5 idiomas (en, es, be, uk, zh)
- **Cantidad de pantallas:** 8 Activities + `BaseActivity` con drawer/toolbar común
- **Arquitectura:** capas `data/`, `ui/`, `model/`, `util/`, `mlkit/`, `data/local/`
- **Autenticación:** Email/Password + Google Sign-In
- **Base de datos:** Firestore (`users/{uid}/myMeds`) + Realtime Database (catálogo público)
  + Room (caché local)
- **Tests:** 12 unit tests + 3 instrumented tests con MockWebServer

---

## Conformidad con la consigna

| Punto | Cumplido | Observaciones |
|---|---|---|
| Múltiples pantallas con navegación | ✅ | 8 Activities + drawer |
| Informe por pantalla con funcionalidades y flujo | ✅ | `README.md` con 7 secciones + capturas |
| `ConstraintLayout` | ✅ | 8 layouts |
| `LinearLayout` (v/h) | ✅ | 65 layouts |
| `Button` + `TextView` | ✅ | 15 + 39 |
| Contenido REAL + imágenes | ✅ | 5 países/medicamentos/datos reales, Glide |
| Eventos | ✅ | onClick, TextWatcher, callbacks |
| Comportamiento dinámico | ✅ | Lista filtrada en vivo, add/remove |
| Pasaje de datos entre Activities | ✅ | `EXTRA_MED_ID`, `EXTRA_COUNTRY_CODES` |
| Firebase Auth (login) | ✅ | Email/Password + Google |
| Firebase Firestore (≥1 doc) | ✅ | `users/{uid}/myMeds` |
| Firebase Auth (registro) | ✅ | `AuthManager.register()` |
| Firestore (colección) | ✅ | CRUD completo |
| Colores/diseño | ✅ | Tema "vyshyvanka" bielorruso |
| Usabilidad | ✅ | Drawer, progress, estados vacíos |
| Clases apropiadas | ✅ | Capas data/ui/model/util/mlkit |
| Descarga de imágenes por URL | ✅ | Glide + Wikimedia |
| Contenido por URL (librería) | ✅ | OpenFDA + RTDB vía OkHttp |
| Notificaciones Toast | ✅ | 17 `Toast.makeText` |
| Variables de String | ✅ | `strings.xml` + 5 locales |
| Variables de Dimensiones | ✅ | `dimens.xml` |
| Variables de Colores | ✅ | `colors.xml` |
| Interacciones con BD | ✅ | add/remove, delete account atómico |
| Conventional commits | ✅ | `feat()/fix()/docs()/…` |
| Extras en envío de paquetes | ✅ | `putExtra` en 6 lugares |
| Patrón de arquitectura (opcional) | ⚠️ | Capas, sin MVC/MVP/MVVM formal |
| Google Maps (opcional) | ❌ | No implementado |
| Base de datos local (opcional) | ✅ | Room |

---

## Datos del firmante

> *Declaro que la aplicación entregada es de mi autoría (y de mi compañero de equipo, si
> corresponde) y que comprendo las consecuencias académicas de cualquier detection de
> plagio o falta de autoría.*

| | |
|---|---|
| **Fecha** | *(completar: ej. 04/08/2026)* |
| **Firma** | *(completar)* |
| **Aclaración** | Krauchanka, Illia |
