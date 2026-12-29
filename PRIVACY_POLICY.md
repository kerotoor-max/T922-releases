# Política de Privacidad y Aviso Médico — T922

**Última actualización:** 29 de diciembre de 2026  
**Aplicación:** T922 (`com.salud.imatinibtracker`)  
**Desarrollador:** tskt (proyecto comunitario gratuito para pacientes con LMC)

---

## 1. Almacenamiento 100 % local y sin servidores propios

**T922** funciona completamente de manera local en el dispositivo del usuario:

- **No operamos servidores externos**, bases de datos en la nube ni cuentas de usuario.
- **No recopilamos, vendemos ni compartimos** datos personales ni datos médicos con terceros.
- **No incluimos anuncios**, rastreadores ni SDKs de analítica.
- Todos los registros que introduces (dosis, horarios de alarma, inventario, hematologías, PCR BCR-ABL, otros estudios, síntomas, otras condiciones médicas, agenda y ficha de emergencia) se almacenan exclusivamente en tu dispositivo mediante el almacenamiento local del WebView (`localStorage`) y respaldo interno privado de la app en Android (`SharedPreferences`).

## 2. Funciones opcionales que envían datos fuera del dispositivo

1. **Asistente e interpretación de informes con IA (Google Gemini — opcional):**
   - La IA está **desactivada por defecto** y solo funciona si tú decides ingresar tu propia clave (`API Key`) gratuita de Google AI Studio en *Ajustes*.
   - Al consultar el asistente o leer un PDF/foto de laboratorio con IA, los datos estrictamente necesarios para esa solicitud (por ejemplo, tratamiento actual, últimas analíticas, síntomas recientes, otras condiciones registradas o el archivo seleccionado) se envían directamente desde tu teléfono a la API de Google Gemini (`generativelanguage.googleapis.com`), bajo los términos y políticas de privacidad de Google.
2. **Exportación y respaldo manual (bajo tu control):**
   - Cuando pulsas *Reporte PDF*, *Enviar / Compartir* o *Guardar en Descargas*, tú eliges explícitamente dónde guardar o con quién compartir el archivo (por ejemplo, tu hematólogo o tu copia personal `.json`).
3. **Comprobación de actualizaciones (canal comunitario):**
   - Al consultar si existe una versión nueva desde *Ajustes → Versión y actualización* (o una comprobación automática silenciosa como máximo una vez cada 24 horas en la compilación firmada), T922 solo realiza una lectura pública (`GET`) del archivo estático `latest.json` alojado en `kerotoor-max/T922-releases`, **sin enviar datos personales, identificadores ni información médica**.

## 3. Permisos de Android utilizados y finalidad

| Permiso | Uso |
| :--- | :--- |
| `POST_NOTIFICATIONS` | Mostrar recordatorios de toma, ayuno, hidratación, agenda e inventario bajo. |
| `SCHEDULE_EXACT_ALARM` | Disparar alarmas puntuales de medicación en el horario elegido por el paciente. |
| `USE_FULL_SCREEN_INTENT` | Mostrar la pantalla de alarma sobre el bloqueo cuando el usuario lo autoriza. |
| `USE_BIOMETRIC` | Desbloquear la app con huella o biometría del sistema si el usuario activa el bloqueo. |
| `RECEIVE_BOOT_COMPLETED` | Reprogramar las alarmas locales tras reiniciar el teléfono o actualizar la app. |
| `VIBRATE` y `WAKE_LOCK` | Emitir vibración y despertar momentáneamente el equipo cuando suena la alarma. |
| `WRITE_EXTERNAL_STORAGE` (solo Android ≤ 9) | Guardar copias `.json` en la carpeta *Descargas* en versiones antiguas de Android. |
| `INTERNET` | Para las solicitudes opcionales a la API de Google Gemini (si el usuario ingresa su API Key) y para comprobar si hay una actualización pública disponible de T922. |

## 4. Conservación y eliminación de datos

- T922 no retiene copias de tus datos fuera de tu dispositivo.
- Puedes **eliminar todos tus datos en cualquier momento** borrando el almacenamiento de la aplicación desde los *Ajustes* de Android o desinstalando T922.
- Puedes borrar registros individuales (PCR, hematologías, estudios, síntomas, condiciones, historial y chat IA) directamente dentro de la app.

## 5. Aviso médico (uso estrictamente informativo)

**T922 no es un dispositivo médico** y no diagnostica, trata, cura ni previene enfermedades.  
Las gráficas, resúmenes PDF, alertas y respuestas opcionales de IA tienen fines exclusivamente informativos y de organización personal para apoyar el seguimiento junto con tu equipo médico. **Nunca suspendas, reduzcas ni modifiques tu tratamiento ni tomes medicamentos nuevos sin consultar primero con tu hematólogo.**

## 6. Contacto

Para dudas sobre esta política o reportes de la aplicación, utiliza el repositorio oficial del proyecto o el canal comunitario donde obtuviste T922.

---

## English Summary (for Google Play Review)

**T922** (`com.salud.imatinibtracker`) is a free, privacy-first personal medication and lab tracker designed for patients living with Chronic Myeloid Leukemia (CML).

- **On-device only:** No developer servers, no user accounts, no ads, no analytics, and no third-party data sharing. All health data stays locally in `localStorage` and app-private `SharedPreferences`.
- **Optional user-supplied AI:** AI features (Google Gemini API) are disabled by default and only contact `generativelanguage.googleapis.com` directly from the device if the user manually supplies their own API key.
- **Update check (community channel):** Optional public `GET` request for static `latest.json` on `kerotoor-max/T922-releases`; zero user or health data is transmitted.
- **Manual exports:** PDF reports and `.json` backups are generated offline on the device and shared only on explicit user action.
- **Data deletion:** Uninstalling the app or clearing app storage permanently deletes all locally stored data.
- **Medical disclaimer:** T922 is strictly an informational and organizational tool, not a medical device. It never diagnoses, prescribes, or recommends changing/stopping prescribed therapy.
