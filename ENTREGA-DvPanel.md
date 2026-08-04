# Entrega — Final Aplicaciones Móviles

> Documento para cargar en DvPanel **al menos 24 hs antes** de la instancia de evaluación.

---

## 1. Dato del estudiante

| Campo | Valor |
|---|---|
| **Apellido y nombre** | Krauchanka, Illia |
| **DNI** |3586780|
| **Legajo** | 960754791 |
| **Email institucional** | illia.krauchanka@davinci.edu.ar |
| **Email de contacto** | ilja.kravchenko@gmail.com |
| **Comisión** | AM-ACN4B |
| **Modalidad** | individual  |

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
| **Carrera** | Analista de Sistemas |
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

## Datos del firmante

> *Declaro que la aplicación entregada es de mi autoría (y de mi compañero de equipo, si
> corresponde) y que comprendo las consecuencias académicas de cualquier detection de
> plagio o falta de autoría.*

| | |
|---|---|
| **Fecha** | 04/08/2026 |
| **Firma** | _________________________________ |
| **Aclaración** | Krauchanka, Illia |
