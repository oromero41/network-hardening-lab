# Network Hardening Lab

**Laboratorio educativo de ciberseguridad · Security Case 01**

Una red social ficticia informa una filtración de nombres y direcciones de clientes. En la revisión posterior se encontraron cuatro debilidades: contraseñas compartidas, la clave predeterminada de la base de datos, falta de reglas de firewall y ausencia de MFA.

Este proyecto enseña a recorrer el caso como analista. Primero separa los hechos de lo que falta investigar, después conecta los riesgos con los controles y al final permite predecir y repetir siete escenarios.

## Abrir el laboratorio

Abre `index.html` en un navegador o publica el repositorio con GitHub Pages. No requiere dependencias, servicios externos ni conexión a una red. El simulador corre en la página y no guarda resultados.

La página tiene cinco etapas:

1. **Briefing** explica el incidente de Coursera y qué datos no se proporcionan.
2. **Hallazgos** explica los cuatro riesgos y qué evidencia real ayudaría a investigarlos.
3. **Respuesta** relaciona los hallazgos con gestión de credenciales, MFA y filtrado de tráfico.
4. **Laboratorio** permite elegir cada prueba, predecir el resultado y ejecutar el escenario con diferentes controles.
5. **Informe** resume las pruebas, ofrece una respuesta de estudio y deja escribir una evaluación propia.

## Ruta de aprendizaje recomendada

En cada escenario, predice primero si el acceso se bloqueará o se permitirá. Luego cambia los controles indicados y ejecuta de nuevo para comparar.

| Prueba | Antes | Después | Qué aprendes |
|---|---|---|---|
| 1. Internet a la base con clave predeterminada | A, B y C apagados | Solo C | El firewall bloquea la ruta antes de revisar la clave. |
| 2. Gestión a la base con clave predeterminada | Solo C | A + C | Una ruta permitida aún exige credenciales válidas. |
| 3. Portal con contraseña compartida | Solo C | A + C | Retirar la credencial compartida corta ese acceso. |
| 4. Portal con contraseña personal robada | A + C | A + B + C | Una contraseña actual puede pasar A. MFA detiene el inicio sin segundo factor. |
| 5. Salida de la base a un destino no aprobado | A + B | A + B + C | El filtrado de salida puede cortar conexiones no aprobadas. |
| 6. Aplicación legítima a la base | A + B + C | Sin cambios | La regla permite la ruta de servicio necesaria. |
| 7. Administradora con cuenta y llave válidas | A + B + C | Sin cambios | La persona autorizada conserva el acceso con MFA. |

Los controles se evalúan en el orden red, credenciales y MFA cuando corresponde. La página explica qué comprueba y qué omite cada resultado. Los escenarios de servicio no usan MFA humano.

## Qué demuestra y qué no

El caso de Coursera confirma una filtración y cuatro hallazgos. No identifica la causa ni proporciona registros. Por eso el proyecto no atribuye el incidente a una de las debilidades. Sugiere qué registros pedir y cómo correlacionarlos.

Los escenarios son ejemplos didácticos inventados para practicar. “Acceso permitido” significa que pasaron las comprobaciones simplificadas del modelo. No demuestra acceso a datos ni una transferencia real. La prueba 2 usa una ruta de gestión permitida para aislar la contraseña de base de datos. En una organización real, los accesos humanos deberían pasar por una ruta administrativa protegida con MFA.

## Archivos

- `index.html` — sitio interactivo de una sola página.
- `assessment.md` — evaluación de riesgo de ejemplo.
- `worksheet.md` — plantilla vacía para practicar antes de leer el ejemplo.

## Publicar con GitHub Pages

En el repositorio, abre **Settings → Pages**. Selecciona **Deploy from a branch**, la rama `main` y la carpeta `/(root)`, y guarda. El archivo publicado en la raíz debe llamarse `index.html`.

## Fuentes

- [NIST SP 800-41 Rev. 1 — Guidelines on Firewalls and Firewall Policy](https://csrc.nist.gov/pubs/sp/800/41/r1/final)
- [CISA — Shifting the Balance of Cybersecurity Risk](https://www.cisa.gov/sites/default/files/2023-10/SecureByDesign_508c.pdf)

Proyecto de aprendizaje basado en el caso de la actividad “Analysis of network hardening” del curso Google/Coursera *Connect and Protect: Networks and Network Security*. La topología y los escenarios del laboratorio son ilustrativos.
