# Network Hardening Lab

## Empieza aquí

👉 **[Abre el laboratorio interactivo](https://oromero41.github.io/network-hardening-lab/)**

Esta página te guía por un caso ficticio de filtración en una red social. Sigue las cinco fases en orden. En el laboratorio, primero predice qué ocurrirá, luego cambia los controles y vuelve a ejecutar la prueba.

## Qué pasó en el caso

La organización informa que una brecha comprometió nombres y direcciones de clientes. En la revisión posterior encuentran cuatro debilidades:

- Los empleados comparten contraseñas.
- La cuenta administradora de la base de datos conserva la contraseña predeterminada.
- El firewall no tiene reglas para filtrar el tráfico entrante y saliente.
- La organización no usa autenticación multifactor (MFA).

El caso de Coursera no incluye registros del incidente ni dice cuál de las cuatro debilidades causó la filtración. Por eso, el proyecto explica los riesgos que hay que corregir y qué evidencia serviría para investigar la causa.

## Recorre el caso en este orden

1. **Briefing** — lee el escenario y separa los hechos de la información que falta.
2. **Hallazgos** — entiende cada debilidad y qué registros pedirías para investigarla.
3. **Respuesta** — relaciona los hallazgos con tres controles: gestión de credenciales, MFA y filtrado de tráfico.
4. **Laboratorio** — elige una prueba, predice el resultado, cambia los controles y ejecuta la simulación.
5. **Informe** — revisa cuáles intentos se bloquearon y cuáles accesos legítimos siguieron funcionando.

Antes de leer el ejemplo de evaluación, intenta escribir tu respuesta en la [plantilla de práctica](worksheet.md). Después compárala con la [evaluación de ejemplo](assessment.md).

## Cómo probar cada escenario

En la fase **Laboratorio**, los controles empiezan apagados. Selecciona el escenario, sigue la preparación que aparece en pantalla y pulsa **Ejecutar prueba**. La secuencia recomendada te ayuda a ver qué control cambia el resultado:

| Prueba | Configuración inicial | Después activa | Qué comprueba |
|---|---|---|---|
| 1. Internet intenta entrar a la base con la clave predeterminada | A, B y C apagados | Solo C | El firewall puede cortar la ruta externa antes de revisar la clave. |
| 2. La red de gestión llega a la base con la clave predeterminada | Solo C | A + C | Una ruta permitida todavía necesita credenciales válidas. |
| 3. Una persona usa una contraseña compartida antigua en el portal | Solo C | A + C | Retirar la cuenta compartida hace que esa clave deje de servir. |
| 4. Una persona tiene una contraseña individual robada, pero no el segundo factor | A + C | A + B + C | MFA detiene el inicio de sesión aunque la contraseña sea correcta. |
| 5. La base intenta conectarse a un destino externo no aprobado | A + B | A + B + C | El filtrado de salida bloquea una conexión no autorizada. |
| 6. La aplicación legítima necesita consultar la base | A + B + C | Sin cambios | Una ruta y cuenta de servicio aprobadas siguen funcionando. |
| 7. Una administradora entra con su cuenta y llave de seguridad | A + B + C | Sin cambios | El acceso humano autorizado funciona con MFA válido. |

**A** representa la gestión de credenciales. Retira las contraseñas iniciales y compartidas. **B** representa MFA. **C** representa las reglas del firewall.

Las pruebas 1 a 5 deben bloquearse después de aplicar el control correspondiente. Las pruebas 6 y 7 deben permitirse para comprobar que la protección no interrumpe el trabajo legítimo.

## Qué significa el resultado

“Acceso permitido” solo significa que pasaron las comprobaciones simplificadas representadas en el laboratorio. No demuestra que alguien haya leído o copiado datos. Los escenarios son ejemplos didácticos, no registros reales del incidente ni pruebas contra una red real.

La prueba 2 permite la ruta de gestión para aislar el efecto de la contraseña predeterminada. En una organización real, el acceso humano a la administración debería estar protegido por MFA mediante una ruta administrativa segura.

## Material del proyecto

- [Plantilla para escribir tu respuesta](worksheet.md)
- [Evaluación de riesgo de ejemplo](assessment.md)
- [Archivo fuente de la página](index.html)

El sitio funciona en el navegador sin instalar nada y no envía tráfico a sistemas externos.

## Referencias

- [NIST SP 800-41 Rev. 1 — Guidelines on Firewalls and Firewall Policy](https://csrc.nist.gov/pubs/sp/800/41/r1/final)
- [CISA — Shifting the Balance of Cybersecurity Risk](https://www.cisa.gov/sites/default/files/2023-10/SecureByDesign_508c.pdf)

Proyecto de aprendizaje basado en la actividad “Analysis of network hardening” del curso Google/Coursera *Connect and Protect: Networks and Network Security*.
