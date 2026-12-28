# Evaluación de riesgos de seguridad

## Caso

Una organización de redes sociales informa que una brecha comprometió datos personales de clientes, incluidos nombres y direcciones. En la revisión posterior se encuentran contraseñas compartidas entre empleados, la contraseña predeterminada en la cuenta administradora de la base de datos, ausencia de reglas de filtrado del firewall y falta de MFA.

El escenario no incluye registros ni identifica la causa exacta. Los hallazgos señalan riesgos que deben remediarse, pero no prueban qué ruta causó la filtración.

## Parte 1 · Métodos seleccionados

1. **Gestión de credenciales y privilegios**, para retirar contraseñas compartidas y predeterminadas y asignar cuentas individuales con permisos mínimos.
2. **Autenticación multifactor**, para requerir una segunda prueba de identidad en los accesos humanos.
3. **Filtrado de firewall entrante y saliente**, para limitar las conexiones a las rutas y destinos que necesita el negocio.

## Parte 2 · Recomendaciones

### 1. Gestión de credenciales y privilegios

Cambiar de inmediato la contraseña predeterminada de la base por un secreto único guardado de forma segura. Retirar cuentas y contraseñas compartidas, revocar las sesiones que puedan estar expuestas y usar cuentas individuales con los permisos mínimos necesarios. Las claves antiguas dejan de funcionar y las acciones quedan mejor asociadas a una persona.

**Frecuencia y validación.** Revisar accesos al incorporar empleados, cambiar roles o retirar acceso. Revisar excepciones mensualmente y cambiar credenciales ante sospecha de exposición. En una prueba controlada, confirmar que la clave antigua falle desde una ruta aprobada y que una acción autorizada aparezca bajo la cuenta correcta. Las cuentas individuales no impiden por sí solas que una persona comparta una clave nueva.

### 2. Autenticación multifactor

Exigir MFA en inicios de sesión humanos, empezando por las cuentas administrativas. Priorizar llaves de seguridad resistentes al phishing y proteger la inscripción y recuperación de factores. Una contraseña robada por sí sola no completa un inicio de sesión que también exige el segundo factor.

**Frecuencia y validación.** La política se aplica en cada inicio de sesión interactivo. Revisar semanalmente los fallos y las cuentas exentas. Comparar una sesión con contraseña y factor ausente frente a otra autorizada con un factor válido. Las sesiones ya abiertas o robadas pueden requerir revocación aparte.

### 3. Filtrado de firewall entrante y saliente

Inventariar los flujos necesarios y documentar origen, destino, servicio y responsable. Permitir solo los flujos aprobados, incluido el acceso de la aplicación a la base. Bloquear el acceso directo de Internet a la base de datos y nuevas salidas a destinos no aprobados. Probar las excepciones y contar con un procedimiento de recuperación antes de aplicar cambios.

**Frecuencia y validación.** Filtrar continuamente, revisar alertas a diario y recertificar reglas mensualmente y después de cambios. Confirmar que el acceso externo directo y un destino de salida no aprobado fallen, y que la aplicación legítima continúe funcionando. Una conexión permitida todavía puede usarse indebidamente si la cuenta o aplicación está comprometida.

## Investigación del incidente

Preservar registros de identidad, firewall, VPN o pasarela administrativa y auditoría de la base de datos. Sincronizar sus horarios y correlacionar cuenta, origen, sesión, consultas y tráfico saliente. Un registro que muestre una conexión no basta para concluir que se copiaron datos. Si faltan registros, documentar esa limitación.

## Conclusión

Los tres métodos cubren los cuatro hallazgos del escenario. Las pruebas 1 a 5 verifican bloqueos esperados. Las pruebas 6 y 7 comprueban que servicios y personal autorizados puedan continuar trabajando. Los intervalos de revisión anteriores son propuestas para este ejercicio y deben ajustarse al riesgo y a la política de la organización.
