# Taller: Del Riesgo Priorizado al Plan de Auditoría

**Asignatura:** ET0114 - Auditoría de Sistemas · Segundo Entregable  
**Docente:** Juan Guillermo Duque Galvis
**Institución:** Institución Universitaria Pascual Bravo  
**Fecha de entrega:** Domingo 1 de noviembre de 2026, 11:59 p. m.  

---

### Integrantes del Grupo
* Carlos Andres Laverde Parra 
* Santiago Garcés Pérez

---

## 1. Presentación del Caso y Justificación de la Elección del Riesgo

### Contexto del Caso
La cafetería "Mundo Delicias", ubicada en el campus de la Institución Universitaria Pascual Bravo en Medellín, es un negocio de comidas rápidas, repostería y bebidas que opera en un espacio físico reducido (aproximadamente 20 m²) con 6 a 8 trabajadores en simultáneo. Su operación técnica y transaccional es de carácter híbrido: conviven medios electrónicos (caja registradora electromecánica básica, pantalla digital de turnos y recepción de transferencias bancarias por Nequi o Daviplata) con un sistema rústico de anotaciones manuales en un cuaderno de papel para el conteo de ventas, pedidos fiados y cuadre de caja nocturno. Nuestra preocupación central como auditores radica en la alta fragilidad del negocio ante la falta de copias de seguridad de sus registros contables, la validación empírica y apresurada de pagos digitales en horas pico, y la inexistencia de protocolos de contingencia documentados.

### Riesgo Prioritario Seleccionado de la Matriz (Taller Sesión 7)
A partir de la matriz de riesgos elaborada en la entrega anterior, seleccionamos para el diseño a profundidad de este plan de auditoría el riesgo de mayor severidad:

* **Identificador en la matriz:** `RSK-01`
* **Activo / Proceso afectado:** `ACT-01` (Cuaderno físico de registro contable, pedidos y ventas diarias).
* **Amenaza que lo explica:** Deterioro accidental por derrame de líquidos (café, gaseosas), grasa de frituras, manipulación constante con manos húmedas, combustión accidental por cercanía a fogones, extravío físico o sustracción no autorizada del mostrador.
* **Vulnerabilidad:** Toda la memoria transaccional y financiera del establecimiento reside en un soporte único en papel, sin digitalización, sin duplicados ni copias de respaldo (backup), y custodiado en una repisa abierta debajo del mostrador a la que tienen acceso libre clientes y trabajadores.
* **Consecuencia posible:** Si el cuaderno se destruye o se pierde, la administración queda a ciegas: pierde la totalidad del registro histórico de ingresos, las cuentas por cobrar a clientes habituales (fiados), la trazabilidad de los gastos menores y el soporte para conciliar las tirillas de la caja registradora. Esto genera descontrol financiero absoluto, disputas internas y la imposibilidad de calcular la utilidad real del periodo.
* **Valoración en la matriz:** 
  * Probabilidad: 4 (Probable, debido al espacio reducido de 20 m² donde se cocinan y sirven alimentos a ritmo acelerado).
  * Impacto: 4 (Grave, al tratarse de la destrucción total de la información primaria del negocio).
  * Nivel de riesgo asignado: $4 \times 4 = 16$ (Prioridad Alta / Crítica).
* **Control actual:** Inexistente. El negocio depende exclusivamente de la presencia física del cuaderno en la repisa y de la confianza informal de que nadie lo dañará ni lo tomará.
* **Control propuesto:** Digitalización fotográfica diaria de las páginas diligenciadas al cierre del turno nocturno, carga organizada en un repositorio cifrado en la nube (Google Drive), y resguardo del cuaderno físico en una caja metálica bajo llave durante las noches.

### ¿Por qué vale la pena dedicarle una auditoría a este riesgo?
No elegimos este riesgo únicamente por haber obtenido la puntuación matemática más alta (16) en la matriz. La justificación real reside en la naturaleza crítica del proceso y en la viabilidad técnica de evaluarlo:

1. **Es un Punto Único de Falla (SPOF):** Mientras que una falla en la pantalla de turnos puede mitigarse temporalmente gritando los pedidos a viva voz, la destrucción del cuaderno destruye permanentemente la memoria financiera del negocio. No existe forma humana de reconstruir de memoria cientos de transacciones manuales.
2. **Es un proceso directamente auditable con evidencia verificable:** A diferencia de aspectos abstractos de gobernanza corporativa, el proceso de respaldo y custodia física permite contrastar de manera tangible el diseño del control (si existen reglas claras y herramientas asignadas) y su operación diaria (si las copias de seguridad fotográficas existen en las fechas acordadas y si el cuaderno físico se almacena de forma segura).
3. **Equilibrio costo-beneficio para la microempresa:** Auditar este riesgo permite proponer mejoras operativas realistas, accesibles y de bajo costo que transforman de inmediato la madurez de seguridad del negocio sin obligar a la cafetería a adquirir un costoso software ERP para el cual su personal aún no está capacitado.

---

## 2. Objetivo Principal de la Auditoría

**Objetivo General:**  
Evaluar si el proceso de registro manual de ventas e ingresos de la cafetería Mundo Delicias cuenta con mecanismos de respaldo periódico y controles de custodia física que garanticen la disponibilidad y la integridad de la información contable frente a eventos de deterioro, pérdida o alteración física durante el mes de octubre de 2026.

---

## 3. Alcance Funcional

Para que la auditoría sea ejecutable y no se diluya en aspectos inalcanzables, delimitamos el alcance en las siguientes seis dimensiones:

1. **Proceso o función revisada:**  
   El ciclo de cierre diario de caja y registro contable, enfocado específicamente en dos actividades: la captura de respaldo de los registros manuales (procedimiento de digitalización/fotografiado) y la custodia física del soporte en papel al finalizar las operaciones del día.
2. **Sistema o componentes incluidos:**  
   * El cuaderno físico de cuentas y pedidos del mes evaluado.
   * El dispositivo móvil o herramienta utilizada por el personal para digitalizar las páginas.
   * El repositorio de almacenamiento digital en la nube (carpeta compartida de Google Drive asignada a la cafetería) donde se alojan las imágenes de respaldo.
   * La infraestructura física de resguardo en el local (gaveta, repisa o caja metálica destinada a guardar el cuaderno fuera de horario).
3. **Población objeto de revisión:**  
   El universo total de hojas contables utilizadas en el cuaderno durante el mes de octubre de 2026 (aproximadamente 31 folios diarios) y la totalidad de los archivos digitales de respaldo generados en ese mismo intervalo.
4. **Periodo de evaluación propuesto:**  
   Del 1 al 31 de octubre de 2026. Este mes es representativo porque corresponde a un periodo académico activo en la I.U. Pascual Bravo, con semanas de parciales y descansos de alta afluencia que ponen a prueba la rigurosidad operativa del personal en días de máxima tensión.
5. **Áreas y responsables involucrados:**  
   * **Administrador / Propietario de la cafetería:** Responsable de definir las directrices de custodia, administrar las credenciales de la cuenta en la nube y autorizar el acceso a la información.
   * **Cajero(s) del turno de cierre:** Responsables operativos de realizar el cuadre final, diligenciar las hojas del cuaderno, tomar las fotos de respaldo y guardar el cuaderno físico al terminar la jornada.
6. **Inclusiones y exclusiones:**  
   * **Inclusiones:** Hojas físicas del cuaderno de ventas de octubre, archivos fotográficos subidos a la nube con sus metadatos (fecha, hora y resolución), inspección física del lugar de guardado del cuaderno en el local y entrevistas con los cajeros sobre la rutina de cierre.
   * **Exclusiones:** Se excluyen del alcance la auditoría contable o tributaria de fondo (no verificaremos si los valores declarados pagan impuestos ni libros contables externos ante la DIAN), la verificación de compras a proveedores mayoristas de alimentos, y los contratos laborales de los empleados.  
   * **Impacto de la exclusión:** Esta exclusión delimita la conclusión del auditor exclusivamente a la **seguridad, disponibilidad e integridad de los datos transaccionales diarios**, sin certificar la salud fiscal ni legal de la empresa.

---

## 4. Criterios de Evaluación

Para juzgar si el control es adecuado, contrastaremos la situación de Mundo Delicias contra los siguientes criterios:

### Criterio 1: Respaldo periódico y verificación de copias de seguridad (ISO/IEC 27001)
* **Condición esperada:** Las copias de respaldo de la información transaccional crítica deben realizarse con una periodicidad definida (mínimo una vez al día al cierre de caja), almacenarse en una ubicación externa segura (nube) y ser verificables en cuanto a integridad y legibilidad (que la foto no esté cortada ni borrosa).
* **Fuente:** Adaptación del control A.8.13 (Copias de seguridad de la información) del Anexo A de la norma internacional ISO/IEC 27001:2022.
* **Justificación de aplicabilidad:** Aunque Mundo Delicias no es una corporación certificada, el principio fundamental de ISO 27001 sobre la disponibilidad de los activos de información aplica universalmente a cualquier organización cuya operación dependa de la memoria de sus datos.

### Criterio 2: Custodia física y protección contra amenazas ambientales (COSO / ISO 27001)
* **Condición esperada:** Los activos físicos que contienen información crítica deben contar con barreras físicas de protección (mecanismo bajo llave) fuera de las horas operativas para prevenir su acceso no autorizado, hurto o destrucción por causas ambientales (humedad, derrames de líquidos, roedores o fuego).
* **Fuente:** Adaptación del control A.7.1 (Perímetros físicos de seguridad y protección de oficinas) de ISO/IEC 27001:2022 y del componente "Actividades de Control" del Marco Integrado de Control Interno (COSO).
* **Justificación de aplicabilidad:** En un establecimiento gastronómico de 20 m² con presencia constante de calor y grasas, no es aceptable dejar un registro único al aire libre. La custodia física bajo llave es un estándar mínimo de prudencia administrativa.

### Criterio 3: Procedimiento interno documentado de cierre de caja (Por confirmar)
* **Condición esperada:** Existencia de una instrucción formal, escrita y comunicada a los colaboradores donde se defina quién es el responsable de digitalizar las ventas del día, el plazo límite para cargar el archivo y a quién se entregan las llaves de resguardo.
* **Fuente:** **«Criterio por confirmar mediante solicitud de la política o instructivo interno vigente de cierre de turno»**.
* **Justificación de aplicabilidad:** Si el control no está formalizado, su cumplimiento dependerá únicamente de la memoria o la buena voluntad del empleado de turno, diluyendo la rendición de cuentas.

---

## 5. Programa de Trabajo y Procedimientos de Auditoría

Diseñamos dos procedimientos complementarios para evaluar tanto el diseño conceptual del control como su operación práctica en la realidad cotidiana de la cafetería.

```
┌────────────────────────────────────────────────────────────────────────┐
│                        PROGRAMA DE TRABAJO                             │
├──────────────────────────────────┬─────────────────────────────────────┤
│   Procedimiento 1: Diseño        │   Procedimiento 2: Operación        │
│   • Entrevista semiestructurada  │   • Muestreo de 10 días de octubre  │
│   • Inspección de herramientas   │   • Cotejo físico vs. foto en nube  │
│   • Revisión de instructivo      │   • Inspección visual en sitio      │
└──────────────────────────────────┴─────────────────────────────────────┘
```

---

### Procedimiento 1: Evaluación del Diseño del Control (Entendimiento y Estructura)

* **Propósito:** Determinar si el control de respaldo y custodia está claramente formulado, si se han asignado los recursos necesarios para llevarlo a cabo y si el personal conoce sus responsabilidades operativas.
* **Paso a paso que realizará el auditor:**
  1. Solicitar una entrevista breve (15 a 20 minutos) con el administrador de la cafetería fuera de la hora pico para indagar si existe una política, guía o indicación escrita sobre qué hacer con el cuaderno al final del día.
  2. Verificar si el negocio cuenta con los recursos asignados para el control: revisar el celular asignado para las fotos, comprobar que la cuenta de almacenamiento en la nube esté activa con espacio disponible, y examinar la caja de seguridad o gaveta con llave en el local.
  3. Entrevistar a dos cajeros que cubren el turno de cierre para contrastar si conocen el procedimiento, qué pasos siguen para fotografiar las hojas y qué hacen si el internet falla.
* **Población o muestra:** 1 administrador y 2 cajeros del turno de la tarde/noche; 1 dispositivo móvil y 1 casillero/caja física.
* **Evidencia esperada:** Instructivo de cierre de caja (en caso de existir), credenciales de acceso al repositorio digital verificadas en pantalla por el administrador, y notas de entrevista firmadas.
* **Posibles excepciones (indicadores de falla en el diseño):**
  * Inexistencia total de un instructivo o contradicciones entre lo que dice el administrador y lo que hacen los cajeros.
  * Que el almacenamiento en la nube pertenezca al correo personal de un empleado temporal y no a una cuenta institucional o administrada por el dueño.
  * Que la caja metálica no tenga llave funcional o que la llave permanezca pegada a la cerradura en todo momento.

---

### Procedimiento 2: Evaluación de la Operación del Control (Pruebas de Cumplimiento e Inspección)

* **Propósito:** Comprobar si las copias de seguridad de las hojas del cuaderno se realizaron oportunamente en la práctica, si los archivos son íntegros y legibles, y si el cuaderno físico se resguarda adecuadamente al finalizar el día.
* **Paso a paso que realizará el auditor:**
  1. **Definir la muestra de auditoría:** De la población de los 31 días del mes de octubre de 2026, seleccionar una muestra no probabilística por juicio profesional de **10 días específicos**, combinando:
     * Días de altísima demanda (ejemplo: viernes de semana de exámenes parciales).
     * Días regulares de mitad de semana (miércoles y jueves).
     * Días de inicio de semana (lunes).
  2. **Inspección digital en la nube:** Ingresar al repositorio en la nube en presencia del administrador y verificar que para cada una de las 10 fechas seleccionadas exista el archivo fotográfico correspondiente.
  3. **Prueba de legibilidad e integridad:** Abrir los 10 archivos y evaluar:
     * Que la imagen contenga la página completa (márgenes visibles, sin cortes en los totales).
     * Que la resolución y el enfoque permitan leer claramente los números, nombres de productos y sumatorias.
     * Que la fecha de creación/modificación del archivo (metadatos) coincida con la noche de la fecha evaluada o a primera hora de la mañana siguiente.
  4. **Cotejo físico contra digital:** Solicitar el cuaderno físico y comparar visualmente 3 folios físicos al azar de la muestra contra las fotos almacenadas en la nube para constatar que no existan tachones, enmiendas o adiciones posteriores a la digitalización.
  5. **Inspección física en sitio (Custodia):** Realizar una visita de inspección en el local al momento del cierre de la jornada (aproximadamente 7:30 p. m.) para observar directamente dónde y cómo se guarda el cuaderno físico, verificando si queda bajo llave o sobre el mostrador.
* **Población o muestra:** 10 folios de ventas del mes de octubre de 2026 inspeccionados digitalmente; 3 folios cotejados físicamente; 1 visita de observación de campo al cierre.
* **Evidencia esperada:** 
  * Capturas de pantalla del explorador de archivos en la nube con nombres de archivo, fechas y tamaños visibles.
  * Registro fotográfico del estado de legibilidad de las copias digitales.
  * Lista de chequeo diligenciada por el auditor registrando hallazgos de coincidencia física vs. digital.
  * Registro de observación del cierre de caja documentando si el cuaderno quedó resguardado bajo llave.
* **Posibles excepciones (indicadores de falla en la operación):**
  * Días seleccionados en los que no existe archivo de fotografía en la nube (respaldo omitido).
  * Fotografías desenfocadas, con reflejos de luz o recortadas que impidan leer los valores contables.
  * Archivos subidos con varios días o semanas de retraso (incumplimiento del plazo diario de respaldo).
  * Cuaderno físico dejado en la repisa abierta debajo del mostrador tras apagar las luces del local.

---

### Matriz de Trazabilidad del Plan de Auditoría

| ID Riesgo | Control a Evaluar | Criterio y Fuente | Procedimiento Paso a Paso | Población o Muestra | Evidencia Esperada | Posibles Excepciones |
|:---:|---|---|---|---|---|---|
| **RSK-01** | **Digitalización y respaldo diario:** Fotografiar folios al cierre y subirlos a Google Drive. | **ISO/IEC 27001 (A.8.13):** Respaldo diario de datos críticos y verificación de integridad. | Inspección digital de archivos en la nube, revisión de metadatos (fecha/hora) y prueba de legibilidad de totales. | 10 días seleccionados del mes de octubre de 2026. | Capturas de pantalla de la carpeta en la nube con nombres, pesos y fechas de subida; copia de las imágenes evaluadas. | Días sin archivo cargado; fotos borrosas o incompletas; metadatos con semanas de retraso frente al día de venta. |
| **RSK-01** | **Custodia física bajo llave:** Guardar cuaderno en caja metálica al término de la jornada. | **COSO / ISO 27001 (A.7.1):** Protección física y salvaguarda de activos de información en papel. | Entrevista sobre asignación de llaves e inspección presencial in situ durante el cierre del local comercial. | 1 entrevista al administrador; 1 inspección física de campo al cierre nocturno. | Acta de entrevista; registro fotográfico del lugar de guardado; lista de chequeo de seguridad física diligenciada. | Cuaderno dejado sobre el mostrador o repisa abierta; llave puesta en la cerradura sin control; caja deteriorada. |

---

## 6. Organización de la Ejecución Propuesta

Para desarrollar la auditoría sin entorpecer el servicio de la cafetería, se establece un cronograma estructurado en cuatro fases de trabajo, con asignación de roles entre los integrantes del equipo:

```
[Fase 1: Preparación] ────► [Fase 2: Solicitud] ────► [Fase 3: Pruebas] ────► [Fase 4: Cierre]
     (Días 1 - 2)                (Días 3 - 5)             (Días 6 - 9)            (Día 10)
```

### Cronograma de Ejecución (10 días hábiles)

* **Fase 1: Preparación y Coordinación (Días 1 y 2):**  
  * Ajuste final de listas de chequeo, guías de entrevista y formatos de muestreo.  
  * Contacto inicial con el administrador de Mundo Delicias para coordinar los horarios de visita fuera de las horas pico de descanso universitario.
* **Fase 2: Solicitud de Información y Diseño (Días 3 a 5):**  
  * Realización de las entrevistas al administrador y cajeros en horario valle (2:30 p. m. a 3:30 p. m.).  
  * Solicitud de acceso visual al repositorio en la nube y confirmación de la existencia del instructivo de cierre.
* **Fase 3: Pruebas de Cumplimiento y Trabajo de Campo (Días 6 a 9):**  
  * Ejecución del muestreo sobre los 10 días de octubre en el repositorio digital.  
  * Cotejo físico de las páginas del cuaderno en el establecimiento.  
  * Visita de observación presencial durante el cierre nocturno del local (7:15 p. m. a 7:45 p. m.).
* **Fase 4: Consolidación y Socialización de Cierre (Día 10):**  
  * Tabulación de excepciones encontradas y análisis de causas.  
  * Reunión de 15 minutos con el administrador para socializar los resultados preliminares y recibir sus comentarios antes del informe final.

### Asignación de Roles en el Equipo Auditor
* **Auditor Líder:** Responsable de la comunicación con el administrador, coordinación del cronograma y conducción de las entrevistas sobre el diseño del control.
* **Auditor de Evidencia Digital:** Encargado de la inspección del repositorio en la nube, revisión de metadatos de los archivos, verificación de legibilidad y tabulación de la muestra.
* **Auditor de Pruebas Físicas:** Responsable de la inspección en el local, verificación de la caja de seguridad, cotejo físico del cuaderno y observación presencial del cierre.

### Recursos Necesarios y Dependencias
* **Dependencias de la organización:** Se requiere la autorización voluntaria del propietario de Mundo Delicias para acceder a las fotos contables del mes y la disposición de los cajeros para responder la entrevista sin interrumpir la atención.
* **Recursos técnicos del equipo:** Computador portátil para tabulación de datos, cámara/celular para registrar evidencia de la infraestructura física (con autorización previa) y formato impreso de lista de chequeo.

### Distinción de Viabilidad Real
* **Lo que podemos realizar efectivamente como estudiantes:** Las entrevistas al personal en mostrador, la inspección visual física del local (repisas, cajas, cámaras), la observación presencial del cierre desde la parte externa/mostrador y el análisis metodológico del control.
* **Lo que queda a nivel de planificación teórica:** Si el administrador decide no compartir el acceso a su cuenta personal o privada de Google Drive por motivos de confidencialidad comercial, el procedimiento de revisión de archivos se simulará con una muestra autorizada o se limitará a la verificación en pantalla guiada por el propio administrador sin descarga de datos.

---

## 7. Declaración de Supuestos y Limitaciones

Para garantizar la honestidad y transparencia del trabajo, declaramos formalmente la separación metodológica de la información:

```
┌────────────────────────────────────────────────────────────────────────┐
│                   CLASIFICACIÓN METODOLÓGICA                           │
├─────────────────────┬──────────────────────────────────────────────────┤
│ 1. Hecho Comprobado │ Observación directa en mostrador del local       │
│ 2. Supuesto         │ Condiciones operativas razonables de fondo       │
│ 3. Por Solicitar    │ Documentos y accesos a requerir formalmente      │
│ 4. Propuesta        │ Procedimientos, criterios y muestras del equipo  │
└─────────────────────┴──────────────────────────────────────────────────┘
```

1. **Hechos comprobados (Observados directamente por el equipo en el campus):**  
   * La cafetería utiliza un cuaderno de papel físico para registrar pedidos, cuentas y ventas diarias.
   * La cafetería opera en un espacio físico estrecho de aproximadamente 20 m² con alta rotación de estudiantes en descansos.
   * La atención al cliente convive con el manejo de dinero en efectivo, transferencias digitales y un sistema de fichos para turnos.
2. **Supuestos de auditoría (Condiciones asumidas para diseñar el plan):**  
   * Asumimos que los trabajadores poseen teléfonos celulares personales con cámara funcional que podrían usarse para el respaldo digital en caso de no existir un dispositivo corporativo.
   * Asumimos que el cuaderno contable contiene únicamente las ventas del día a día y que los registros de compras a proveedores grandes se manejan de forma separada por el dueño.
   * Asumimos que la cuenta de correo donde se guardan los archivos en la nube tiene configurado el idioma y la zona horaria de Colombia (UTC-5) para que los metadatos de hora sean consistentes.
3. **Información por solicitar formalmente:**  
   * El instructivo o procedimiento formal escrito que rige el cierre de turno y la entrega de cuentas.
   * El acceso de solo lectura o visualización guiada a la carpeta de Google Drive donde reposan los respaldos del mes de octubre de 2026.
   * La confirmación sobre quiénes poseen copia de las llaves del mueble o caja de seguridad donde duerme el cuaderno.
4. **Propuestas exclusivas del equipo auditor:**  
   * La delimitación del objetivo principal y el alcance al mes de octubre de 2026.
   * La selección por muestreo intencional de 10 fechas críticas en lugar de revisar el 100% de los días.
   * Los criterios de legibilidad y ventana horaria de subida de archivos inspirados en el control A.8.13 de ISO/IEC 27001.

> **Aclaración ética y metodológica:** El presente documento corresponde a un **plan de trabajo y diseño de pruebas de auditoría**. En ningún momento se formulan conclusiones definitivas sobre la eficacia del control ni se certifica el cumplimiento o incumplimiento de la cafetería Mundo Delicias, dado que las pruebas de campo no han sido ejecutadas ni se han recolectado formalmente las muestras documentales del periodo.

---

## 8. Fuentes de Información y Referencias Normativas

* **Axelos.** (2019). *ITIL Foundation: ITIL 4 Edition*. TSO (The Stationery Office). (Referencia base de clase sobre continuidad de servicios e incidentes).
* **Committee of Sponsoring Organizations of the Treadway Commission (COSO).** (2013). *Control Interno - Marco Integrado*. (Referencia base sobre segregación de responsabilidades y custodia de activos).
* **Duque, J.** (2026). *ET0114 - Auditoría de Sistemas: Sesión 3 (Normas y estándares internacionales) y Sesión 7 (Matriz de análisis de riesgos)*. Institución Universitaria Pascual Bravo.
* **International Organization for Standardization / International Electrotechnical Commission.** (2022). *ISO/IEC 27001:2022 - Information security, cybersecurity and privacy protection — Information security management systems — Requirements*. Ginebra: ISO. (Controles adaptados: A.8.13 Copias de seguridad y A.7.1 Seguridad física).
* **Taller Previo Anexo:** Repositorio del curso - *Taller: Matriz Inicial de Riesgos de Sistemas (Sesión 7)*, fila de riesgo `RSK-01` (Cuaderno contable de ventas).
