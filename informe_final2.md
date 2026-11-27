# Informe Final de Auditoría de Sistemas y Plan de Acción

**Asignatura:** ET0114 · Auditoría de Sistemas

**Docente:** Juan Duque

**Institución:** Institución Universitaria Pascual Bravo

**Organización evaluada:** Cafetería "Mundo Delicias" (Campus Pascual Bravo, Medellín)

**Integrantes:** Carlos Andrés Laverde Parra y Santiago Garcés Pérez

**Fecha de entrega:** 27 de noviembre de 2026

## 1. Identificación y Evolución del Caso

Durante el semestre hemos analizado la operación de **Mundo Delicias**, una cafetería tradicional con presencia en el campus desde 1991. Quienes estudiamos aquí conocemos su dinámica: en un local compacto de unos 20 metros cuadrados, entre 6 y 8 trabajadores atienden filas simultáneas (*Fila Colegio* y *Fila Universidad*) durante los descansos de 15 a 20 minutos entre clases.

Al volver al punto de venta para tomar registro fotográfico de campo, notamos una mejora importante en su operación: **implementaron recientemente un terminal de pagos QR (Bold) con pantalla y confirmación por voz** que anuncia en voz alta el monto recibido. Este avance mitiga de forma práctica el riesgo `RSK-02` de nuestra matriz (comprobantes de transferencia falsos o editados).

Sin embargo, esas mismas fotografías confirmaron que nuestro riesgo prioritario (**`RSK-01`**, nivel $4 \times 4 = 16$) sigue vigente: justo al lado del terminal QR y de las calculadoras, sobre el mostrador de acero inoxidable, permanece el **cuaderno argollado azul (`ACT-01`)** donde anotan a mano las ventas, los pedidos y el cuadre diario. Como no tienen una copia de seguridad garantizada ni resguardo bajo llave, cualquier derrame de líquidos, grasa o extravío borraría su memoria financiera. Por eso mantenemos este riesgo como el foco de nuestra auditoría, apoyándonos en **ISO/IEC 27001** (integridad y disponibilidad de la información) y **COSO** (control interno y custodia de activos).

## 2. Resumen Ejecutivo

Este informe presenta los resultados de evaluar los controles de respaldo digital y custodia física del cuaderno de ventas de **Mundo Delicias** durante las últimas dos semanas de noviembre, con corte hasta hoy (**del 16 al 27 de noviembre de 2026**).

> **Aclaración ética sobre evidencia real y simulada:** Las observaciones sobre la distribución física del local, el sistema de turnos digital, el terminal QR de Bold con voz y la ubicación del cuaderno azul sobre el mostrador son **hechos reales verificados mediante fotografías tomadas por el equipo**. No obstante, dado que no tenemos autorización para acceder a las cuentas privadas de Google Drive ni a los registros contables internos del propietario, **las entrevistas, los registros de respaldo digital y la inspección del cierre nocturno son SIMULADOS** con fines académicos para demostrar la ejecución de la prueba sin inventar datos privados reales.

En la prueba simulada sobre una muestra de **6 días** dentro de este periodo, **4 días cumplieron correctamente** con el respaldo fotográfico en la nube, pero se identificaron dos hallazgos concretos:

* **`H-01` (Respaldos incompletos o ilegibles):** En dos jornadas de la muestra falló el respaldo digital (un día sin foto cargada y otro con imagen borrosa/recortada).

* **`H-02` (Custodia física insuficiente):** El cuaderno permanece expuesto en el mostrador durante la atención y no se guarda bajo llave al finalizar la jornada.

Para resolverlo sin afectar la agilidad del negocio, proponemos un plan de acción sencillo basado en una revisión visual de 30 segundos al cierre y el uso efectivo de un cajón o caja con llave.

## 3. Objetivo y Alcance Funcional

* **Objetivo de auditoría:** Evaluar si el proceso de registro manual de ventas de Mundo Delicias cuenta con mecanismos de respaldo periódico y controles de custodia física que aseguren la disponibilidad e integridad de la información contable entre el 16 y el 27 de noviembre de 2026.

* **Proceso revisado:** Cierre diario de caja, captura fotográfica de las hojas del cuaderno hacia la nube y almacenamiento físico del soporte al terminar el turno.

* **Componentes incluidos:** El cuaderno argollado físico de ventas, el dispositivo móvil usado para fotografiar las páginas, la carpeta compartida en Google Drive y el cajón o caja de resguardo en el local.

* **Periodo y población:** Del **16 al 27 de noviembre de 2026** (recta final del semestre académico, época de exámenes finales y alta rotación). La población comprende los **10 días hábiles** de operación en ese intervalo (con corte de cierres nocturnos hasta el 26 de noviembre y verificación en sitio el 27 de noviembre), de los cuales se seleccionó una muestra intencional de **6 días**.

* **Inclusiones y exclusiones:** Se incluyó la verificación de existencia, fecha y nitidez de las copias en Drive, el cotejo contra folios físicos y la custodia nocturna. Se excluyeron la auditoría tributaria ante la DIAN, los pagos electrónicos procesados por el nuevo terminal Bold QR, las compras a proveedores y los contratos del personal. Por ello, nuestra conclusión se limita estrictamente a la **disponibilidad e integridad operativa del registro manual de ventas**.

## 4. Criterios, Metodología y Transparencia de Datos

### Criterios de Evaluación

1. **Respaldo diario legible e íntegro:** Las hojas diligenciadas del cuaderno deben respaldarse diariamente al cierre mediante una fotografía completa y nítida en una ubicación externa (nube).

   *Fuente:* Adaptación del control **A.8.13 (Copias de seguridad)** de **ISO/IEC 27001:2022** y criterio operativo ficticio definido para el ejercicio (carga antes de las 8:30 p.m.).

2. **Custodia física bajo llave:** Los registros físicos críticos deben guardarse bajo llave fuera del horario de atención para protegerlos de derrames, humedad o acceso no autorizado.

   *Fuente:* Adaptación del control **A.7.1 (Seguridad física)** de **ISO/IEC 27001:2022** y el componente *Actividades de Control* de **COSO**.

### Procedimientos Aplicados (Papel de Trabajo `PT-01`)

* **Procedimiento 1 (Diseño):** Entrevista simulada con el administrador y dos cajeros de cierre, más verificación de recursos (espacio en Google Drive, titularidad de la cuenta y estado de la cerradura del cajón).

* **Procedimiento 2 (Operación):** Revisión en Google Drive de una muestra de **6 días** (combinando viernes de alta demanda y días regulares de final de semestre) para comprobar existencia, metadatos de hora y nitidez de las fotos; cotejo de 2 folios contra el cuaderno físico; e inspección presencial simulada al cierre del local (7:30 p.m.).

### Distinción de la Información Utilizada

| Tipo de información | Detalle en el caso Mundo Delicias | 
| ----- | ----- | 
| **Hechos comprobados (Fotos en sitio)** | Distribución del local (~20 m²), filas separadas (*Colegio* y *Universidad*), visualizador digital de turnos (`40`), implementación del terminal **Bold QR con voz**, y ubicación abierta del **cuaderno argollado azul** en el mostrador junto a las calculadoras. | 
| **Supuestos de trabajo** | Uso de red Wi-Fi compartida o datos móviles convencionales para subir las fotos, disponibilidad de cámara funcional en el celular del encargado y manejo separado de facturas de proveedores grandes. | 
| **Información simulada** | Las respuestas de las entrevistas, los 6 registros evaluados en Google Drive, sus metadatos de subida y la observación del local tras apagar las luces a las 7:30 p.m. | 

## 5. Resultados y Hallazgos

En la muestra simulada de 6 días (`PT-01`), **4 jornadas (67 %) cumplieron sin novedades**: las fotografías estaban cargadas la misma noche, se leían con claridad y coincidían con los apuntes del cuaderno. Sin embargo, las excepciones encontradas en las otras 2 jornadas y en la custodia física se documentan en dos hallazgos:

### Hallazgo H-01: Omisión y falta de legibilidad en los respaldos fotográficos diarios

* **Criterio:** Cada folio diario debe respaldarse al cierre mediante una fotografía completa y legible cargada en Google Drive (ISO/IEC 27001 A.8.13 y criterio operativo del ejercicio).

* **Condición:** En la revisión simulada de los 6 días seleccionados de noviembre (`PT-01`), se detectaron dos excepciones:

  1. El **viernes 20 de noviembre** no se encontró ningún archivo cargado en la carpeta de respaldo.

  2. El **martes 24 de noviembre** el archivo existía, pero la imagen estaba borrosa y recortada en la esquina inferior, impidiendo leer el total de ventas en efectivo.

* **Causa:** *Pendiente de confirmar formalmente.* En la entrevista simulada se identificó que el afán por cerrar en días de alta afluencia y la ausencia de una revisión rápida de la foto antes de salir del local propician estos descuidos.

* **Efecto o riesgo:** *Efecto observado:* Dos días de la muestra quedaron sin respaldo utilizable. *Riesgo posible:* Ante un derrame de bebida o pérdida del cuaderno, sería imposible reconstruir los ingresos de esas jornadas.

* **Recomendación:** Realizar un chequeo visual de 30 segundos antes de apagar la luz: abrir la foto recién tomada, confirmar que se vean los cuatro bordes de la hoja con números nítidos y verificar que aparezca subida en Drive.

### Hallazgo H-02: Exposición física del cuaderno contable y ausencia de resguardo bajo llave

* **Criterio:** Los soportes físicos con información contable crítica deben permanecer bajo llave fuera del horario de atención (ISO/IEC 27001 A.7.1 y marco COSO).

* **Condición:** En nuestra visita fotográfica real observamos que durante el servicio el cuaderno azul permanece sobre el mostrador metálico junto a bebidas, calculadoras y el terminal QR. En la inspección simulada de cierre (7:30 p.m.), el cuaderno se dejó en una repisa abierta bajo el mostrador y el cajón con cerradura tenía la llave puesta.

* **Causa:** *Pendiente de confirmar formalmente.* Obedece a la costumbre de dejar el cuaderno a la mano para abrir rápido a las 6:00 a.m. del día siguiente y a la falta de asignación formal de la llave.

* **Efecto o riesgo:** *Efecto observado:* El registro queda sin protección física durante toda la noche. *Riesgo posible:* Exposición directa a derrames durante el aseo nocturno, humedad o manipulación por terceros sin dejar rastro.

* **Recomendación:** Guardar el cuaderno cada noche dentro de un cajón o caja metálica cerrada con llave, dejando la llave bajo custodia exclusiva del administrador o encargado de apertura.

## 6. Conclusión y Limitaciones

### Conclusión Reflexiva

Este ejercicio nos dejó claro que auditar un negocio real como **Mundo Delicias** exige empatía operativa antes que burocracia. Cuando vimos que implementaron por iniciativa propia el terminal QR de Bold con confirmación por voz, confirmamos que los dueños sí buscan soluciones prácticas para evitar pérdidas cuando la tecnología es sencilla y rápida.

Bajo esa misma lógica, concluimos que **el control sobre su cuaderno contable funciona parcialmente, pero sigue siendo vulnerable**. Fotografiar las hojas hacia Google Drive es una práctica viable que ya cubre gran parte de la operación, pero sin una revisión mínima de calidad de imagen y sin guardar el cuaderno bajo llave al cerrar el local, el negocio sigue expuesto a perder su información financiera por un accidente cotidiano en el mostrador.

### Limitaciones

* **Carácter simulado:** Los resultados de cumplimiento y porcentajes corresponden a una muestra ficticia diseñada para validar el plan de auditoría; no representan una evaluación real de la gestión administrativa del local.

* **Ventana temporal:** Evaluar el periodo del 16 al 27 de noviembre permite detectar hábitos operativos recientes en época de alta demanda, pero no permite generalizar el comportamiento de todo el año.

* **Causas por confirmar:** Al no contar con acceso a políticas internas escritas, las causas raíz de las excepciones quedan registradas como pendientes de confirmar.

## 7. Plan de Acción Propuesto

| ID Hallazgo | Acción Propuesta | Responsable Propuesto | Prioridad y Justificación | Plazo Propuesto | Evidencia de Cierre | 
| ----- | ----- | ----- | ----- | ----- | ----- | 
| **H-01** | Establecer una rutina de 30 segundos al cierre: tomar la foto con buena luz verificando los cuatro bordes de la página, hacer zoom para comprobar que los totales se lean bien y confirmar su carga en Google Drive. | Cajero(a) de turno de cierre (supervisado por el Administrador). | **Alta:** Es la única copia de respaldo de las ventas; sin ella, un derrame en el mostrador borra la contabilidad del día. | 10 días calendario (sujeto a acuerdo). | Revisión de los siguientes 6 días hábiles en Drive con el 100 % de las fotos cargadas esa misma noche y legibles. | 
| **H-02** | Asignar un cajón con cerradura funcional o caja metálica pequeña para guardar el cuaderno al apagar las luces, retirando la llave para entregarla al responsable de apertura. | Administrador / Propietario de la cafetería. | **Media-Alta:** Protege el cuaderno original contra derrames de aseo nocturno, humedad o manipulación indebida. | 7 días calendario (sujeto a acuerdo). | Fotografía del cajón/caja cerrada con llave al cierre del local y acuerdo verbal/escrito de custodia de la llave. | 

## 8. Referencias y Anexo (`PT-01`)

### Referencias

* **COSO.** (2013). *Control Interno — Marco Integrado*. Committee of Sponsoring Organizations of the Treadway Commission.

* **Duque, J.** (2026). *ET0114 · Auditoría de Sistemas: Guías de clase y talleres (Matriz de Riesgos, Plan de Auditoría e Informe Final)*. I.U. Pascual Bravo.

* **ISO/IEC.** (2022). *ISO/IEC 27001:2022 — Seguridad de la información. Controles A.8.13 (Copias de seguridad) y A.7.1 (Seguridad física)*.

* **Evidencia de campo del equipo:** Registro fotográfico tomado en el campus de la I.U. Pascual Bravo (27 de noviembre de 2026) y entregas previas del repositorio (`RSK-01`).

### Anexo: Papel de Trabajo `PT-01` (Muestra Simulada: 16 al 27 de Noviembre de 2026)

* **Naturaleza:** Datos **SIMULADOS** sobre una muestra intencional de 6 días hábiles comprendidos entre el 16 y el 27 de noviembre de 2026.

* **Criterio:** Carga en Drive antes de las 8:30 p.m. del mismo día, imagen completa/legible y resguardo físico bajo llave al cierre.

| Fecha Evaluada (Nov 2026) | Contexto del Día | Archivo en Drive (Simulado) | Hora de Carga | Legibilidad y Cotejo Físico | Resultado | 
| ----- | ----- | ----- | ----- | ----- | ----- | 
| **Martes 17/11/2026** | Inicio de semana | `Ventas_17Nov2026.jpg` | 7:40 p.m. | Cumple (nítida; coincide con cuaderno) | Sin excepción | 
| **Viernes 20/11/2026** | Alta demanda | *No encontrado* | N/A | N/A | **Excepción (`H-01`):** Omisión de respaldo | 
| **Lunes 23/11/2026** | Inicio de semana | `Ventas_23Nov2026.jpg` | 7:50 p.m. | Cumple (nítida y completa) | Sin excepción | 
| **Martes 24/11/2026** | Exámenes finales | `Ventas_24Nov2026.jpg` | 8:05 p.m. | **Falla:** Foto borrosa y total recortado | **Excepción (`H-01`):** Baja integridad | 
| **Miércoles 25/11/2026** | Jornada regular | `Ventas_25Nov2026.jpg` | 7:42 p.m. | Cumple (nítida; coincide con cuaderno) | Sin excepción | 
| **Jueves 26/11/2026** | Cierre de periodo | `Ventas_26Nov2026.jpg` | 7:38 p.m. | Cumple (nítida y completa) | Sin excepción | 

**Nota de observación física (Real en atención + Simulada al cierre):**

Durante la visita en horario de atención se fotografió el cuaderno argollado azul ubicado libremente sobre el mostrador junto al terminal QR Bold y las calculadoras. En la simulación de cierre (7:30 p.m.), el cuaderno fue dejado en la repisa inferior sin llave, sustentando el hallazgo **`H-02`**.