# Taller: Matriz Inicial de Riesgos de Sistemas

**Asignatura:** ET0114 - Auditoría de Sistemas · Sesión 7
**Docente:** Juan Duque

* Carlos Andrés Laverde Parra
* Santiago Garcés Pérez

---
## 1. Contexto Actualizado del Caso

* **Organización:** Cafetería "Mundo Delicias" (Campus I.U. Pascual Bravo).
* **Proceso analizado:** El proceso de atención al cliente, recaudo y registro de ventas en mostrador.
* **Descripción breve (contexto y preocupación):**  
En Mundo Delicias la atención es sumamente rápida y concurrida, especialmente en los 15 a 20 minutos de descanso universitario. El negocio opera de forma híbrida: reciben dinero en efectivo usando una caja registradora básica, aceptan transferencias por Nequi o Bancolombia en un celular, organizan la fila con fichos numerados y una pantalla, y anotan todo el cuadre de ventas a mano en un cuaderno. Nuestra principal preocupación es que el negocio depende totalmente de la memoria y la confianza: si el cuaderno se daña no hay respaldo de nada, si alguien muestra un comprobante de pago falso es fácil que pase desapercibido por el afán, y si la pantalla de turnos falla, la fila colapsa por completo.

---

## 2. Supuestos de Trabajo

Como no tenemos acceso a las cuentas bancarias ni a la administración interna de la cafetería, basamos nuestro análisis en observaciones directas y en los siguientes supuestos lógicos:

1. **Conexión a internet común:** Suponemos que la cafetería no tiene una red empresarial ni datos dedicados para validar pagos; usan una conexión Wi-Fi compartida o los datos normales del celular del negocio.
2. **Cámaras sin monitoreo técnico:** Las cámaras que se ven en el techo parecen estar conectadas a un grabador (DVR) que está ahí mismo en el local, pero asumimos que nadie le hace mantenimiento preventivo ni revisa periódicamente si el disco duro todavía tiene espacio para guardar videos.
3. **Manejo del cuaderno:** Asumimos que el cuaderno de cuentas se queda durante todo el día en una repisa abierta debajo del mostrador, al alcance del personal y cerca de donde preparan y sirven comida, y por la noche se guarda en un cajón común sin llave.
4. **Roles compartidos entre los trabajadores:** Asumimos que los 6 a 8 trabajadores no tienen roles fijos en un sistema; cualquiera de ellos puede recibir plata en caja, entregar pedidos o despachar en horas pico según la necesidad del momento.

---

## 3. Identificación de Activos y Procesos Concretos

Para no auditar "todo el negocio" de forma abstracta, seleccionamos cinco activos y procesos puntuales que son vitales para el día a día de Mundo Delicias:

1. **ACT-01: El cuaderno físico de ventas y pedidos (Activo de información en papel):**  
   Es el libro contable de la cafetería. Ahí anotan a mano lo que se vende, los pedidos especiales, los fiados y el balance diario. Si este cuaderno no existe o se destruye, la cafetería pierde todo su historial financiero.
2. **ACT-02: El proceso de cobro y validación de transferencias digitales (Proceso transaccional):**  
   Es el procedimiento mediante el cual un cliente paga por Nequi, Daviplata o Bancolombia y el cajero confirma que la plata realmente entró antes de entregarle su pedido.
3. **ACT-03: El sistema de fichos y pantalla visualizadora de turnos (Activo de servicio / tecnología):**  
   Es la pantalla que muestra los números y los fichos que se le entregan a los estudiantes para reclamar la comida. Es el corazón operativo para que no haya desorden ni reclamos en el mostrador.
4. **ACT-04: La caja registradora y el efectivo en la gaveta (Activo físico y financiero):**  
   La máquina donde digitan las ventas en efectivo, sale la tirilla básica de papel y se guarda el dinero de las compras presenciales a lo largo del día.
5. **ACT-05: El sistema de cámaras de seguridad y grabador DVR (Infraestructura de seguridad física):**  
   Las cámaras ubicadas en el local y el equipo donde quedan guardadas las grabaciones para vigilar la caja, las despensas y la zona de atención.

---

## 4. Escala de Evaluación y Cálculo de Riesgo

Para calificar cada riesgo utilizamos la escala recomendada en clase de 1 a 5, calculando el nivel final como:

$$\\text{Nivel de Riesgo} = \\text{Probabilidad} \\times \\text{Impacto}$$

* **Probabilidad:** De 1 (raro que suceda) a 5 (muy probable que pase frecuentemente en ese entorno).
* **Impacto:** De 1 (consecuencia menor que se soluciona fácil) a 5 (afecta gravemente el negocio, las finanzas o la operación).
* **Prioridades:**  
  * **Alta (15 a 25):** Riesgos críticos que deben controlarse de inmediato.
  * **Media (8 a 14):** Riesgos importantes que necesitan mejoras a corto plazo.
  * **Baja (1 a 7):** Riesgos tolerables que se pueden monitorear con calma.

---

## 5. Matriz Consolidada de Riesgos

La siguiente tabla resume los riesgos encontrados, ordenados desde el más urgente hasta el de menor impacto:

| ID | Activo Afectado | Amenaza | Vulnerabilidad | Riesgo (Situación y Consecuencia) | P | I | Nivel | Control Actual | Control Propuesto | Prioridad |
|:---:|---|---|---|---|:---:|:---:|:---:|---|---|:---:|
| **RSK-01** | ACT-01: Cuaderno de cuentas | Derrame accidental de café/aceite, daño por agua o robo. | La información está en un solo cuaderno de papel, sin copias y sin guardar bajo llave. | Si el cuaderno se moja, se quema o se pierde, se borra toda la contabilidad y no hay forma de saber cuánto se vendió ni cuánto dinero falta. | 4 | 4 | **16** | No hay respaldo; solo confían en que el cuaderno siempre está en la repisa. | Tomar fotos diarias con el celular al cerrar la caja, subirlas a Google Drive y guardar el cuaderno en un cajón con llave. | **Alta** |
| **RSK-02** | ACT-02: Cobro por transferencias | Clientes que muestran comprobantes editados o capturas viejas. | El cajero mira el celular del cliente a la carrera por el afán de la fila y no revisa la cuenta propia. | Si reciben un comprobante falso, entregan comida sin recibir el pago, acumulando pérdidas todos los días sin darse cuenta a tiempo. | 4 | 3 | **12** | Mirar de reojo la pantalla del celular del cliente para ver si coincide el valor. | Poner un celular exclusivo en caja o un bafle con sonido de notificación oficial para validar el pago antes de entregar el ficho. | **Media-Alta** |
| **RSK-03** | ACT-04: Caja registradora y efectivo | Errores al dar vueltas, cobros mal cobrados o pérdida de billetes. | Varios empleados abren la caja y el cuadre de plata solo se hace tarde en la noche. | Si al final del día falta dinero en caja, nadie sabe a qué hora ni quién se equivocó, generando descuadres y desconfianza en el equipo. | 3 | 3 | **9** | Hacen un solo cuadre al final del día comparando el reporte de la máquina con el dinero. | Hacer dos arqueos rápidos al día (10:30 a.m. y 2:00 p.m.) con una hoja firmada por el cajero de turno y guardar el exceso en un buzón seguro. | **Media** |
| **RSK-04** | ACT-03: Pantalla de turnos | Apagón eléctrico, daño del cable o bloqueo de la pantalla. | El visualizador no tiene batería de respaldo ni hay un protocolo escrito para contingencias. | Si la pantalla se apaga en hora pico, los empleados tienen que gritar los turnos, la gente no escucha por el ruido, se embolatan pedidos y la fila colapsa. | 3 | 3 | **9** | Ninguno formal; cuando falla, los trabajadores gritan los números al aire. | Conectar la pantalla a una pequeña UPS con batería (20 minutos) y tener un tablero acrílico con marcadores listo para anotar números a mano. | **Media** |
| **RSK-05** | ACT-05: Cámaras de vigilancia (CCTV) | Daño del disco duro del grabador o desconfiguración de la hora. | Nadie revisa periódicamente si el equipo sigue grabando ni cuántos días conserva de video. | Si se pierde dinero o hay una discusión con un cliente y las cámaras no grabaron nada, el negocio no tiene cómo revisar lo sucedido ni defenderse. | 3 | 2 | **6** | Las cámaras están prendidas y muestran imagen en pantalla, pero nadie revisa grabaciones pasadas. | Lista de chequeo cada dos semanas para verificar que el grabador guarde al menos 30 días de video y tenga la fecha y hora correctas. | **Baja** |

---

## 6. Explicación Detallada de Cada Riesgo

Para entender a fondo la matriz, a continuación explicamos cada riesgo de forma detallada, mostrando con claridad por qué la amenaza es distinta a la vulnerabilidad y por qué propusimos controles que se puedan verificar en la vida real.

---

### Riesgo 1: Pérdida o deterioro total del cuaderno contable (RSK-01)

* **Activo afectado:** ACT-01 (Cuaderno físico de ventas y pedidos).
* **Amenaza:** Que se riegue una gaseosa, café o grasa caliente sobre el mostrador, o que alguien se lleve el cuaderno por equivocación o robo. La amenaza es el evento externo que puede destruir el cuaderno.
* **Vulnerabilidad:** La debilidad propia del negocio es tener toda su información financiera en un solo cuaderno de papel, sin fotocopias, sin registros digitales y dejándolo en una repisa abierta donde cualquiera tiene acceso.
* **Situación de riesgo y consecuencia:** Si ocurre un accidente con líquidos durante la atención o el cuaderno se extravía, la cafetería pierde absolutamente todo su registro de ingresos, los pedidos por entregar y las cuentas pendientes. La consecuencia directa es que no podrán cuadrar caja, no sabrán cuánto ganaron en la semana y perderán control total sobre sus números.
* **Evaluación:** 
  * **Probabilidad (4):** En una cocina y mostrador de apenas 20 m² donde se mueven bebidas y fritos todo el día, es muy probable que ocurra un accidente con líquidos.
  * **Impacto (4):** Es un golpe durísimo para el negocio porque se pierde información irrecuperable.
  * **Nivel de riesgo:** $4 \\times 4 = 16$ (Prioridad Alta).
* **Control actual:** No existe ningún control. Solo confían en que el cuaderno siempre va a estar ahí donde lo dejaron.
* **Control propuesto (concreto y verificable):**  
  1. Al terminar la jornada, la persona encargada debe tomarle fotos claras con el celular a las hojas del día y subirlas a una carpeta compartida de Google Drive creada para la cafetería.  
  2. Guardar el cuaderno físico dentro de una caja metálica pequeña con llave que se queda bajo la custodia del administrador por las noches.
* **Justificación de la prioridad:** Es el riesgo más peligroso porque representa un "punto único de falla". Si este cuaderno se destruye, no hay de dónde recuperar la información.

---

### Riesgo 2: Pagos falsos con comprobantes de transferencia adulterados (RSK-02)

* **Activo afectado:** ACT-02 (Proceso de cobro y validación de transferencias digitales).
* **Amenaza:** Compradores que intentan engañar al cajero mostrando pantallazos editados de transferencias, fotos viejas o aplicaciones que simulan pagos bancarios.
* **Vulnerabilidad:** La debilidad es el método de verificación del cajero, quien por atender rápido a la fila solo mira la pantalla del teléfono del comprador de reojo durante dos segundos, sin comprobar si la plata realmente entró a la cuenta de la cafetería.
* **Situación de riesgo y consecuencia:** Si un cliente muestra una imagen falsa y el cajero le cree sin verificar, la cafetería entrega pasteles o almuerzos gratis. La consecuencia es que al final del día la cuenta bancaria va a tener menos dinero del que dice la registradora, acumulando pérdidas diarias difíciles de rastrear.
* **Evaluación:**
  * **Probabilidad (4):** En las cafeterías universitarias es una práctica conocida; con el afán de los cambios de clase, los estudiantes saben que los cajeros casi no miran el celular con calma.
  * **Impacto (3):** Una sola empanada no quiebra el negocio, pero si pasa varias veces al día todos los meses, la fuga de dinero se vuelve considerable.
  * **Nivel de riesgo:** $4 \\times 3 = 12$ (Prioridad Media-Alta).
* **Control actual:** El cajero simplemente se asoma a mirar el celular del cliente y confía en el valor que ve en pantalla.
* **Control propuesto (concreto y verificable):**  
  Dejar un celular institucional exclusivo para la caja conectado a un parlante bluetooth pequeño con el sonido activado. El cajero solo podrá entregar el ficho de comida cuando el parlante anuncie en voz alta la llegada del dinero o cuando él mismo vea la notificación oficial en la pantalla del celular del negocio, verificando los últimos dígitos de la transacción.
* **Justificación de la prioridad:** Es una pérdida directa de dinero en efectivo que afecta la rentabilidad diaria del negocio.

---

### Riesgo 3: Descuadres de dinero en la caja registradora (RSK-03)

* **Activo afectado:** ACT-04 (Caja registradora y efectivo en gaveta).
* **Amenaza:** Errores humanos al entregar las devueltas, cobros no registrados o retiro no autorizado de billetes por parte de algún trabajador.
* **Vulnerabilidad:** Que varios empleados meten la mano a la misma caja durante todo el día sin que nadie rinda cuentas de su turno, y que el conteo de la plata solo se hace una vez al día cuando ya van a cerrar.
* **Situación de riesgo y consecuencia:** Si se registran ventas mal cobradas o faltan billetes al cierre de la noche, es imposible saber en qué momento del día ocurrió el error o quién fue el responsable. La consecuencia son pérdidas económicas para el dueño y un ambiente de desconfianza entre los compañeros de trabajo.
* **Evaluación:**
  * **Probabilidad (3):** Con tanta gente pidiendo al mismo tiempo y tanta rapidez, es muy normal que alguien se equivoque entregando un billete o dando mal el cambio.
  * **Impacto (3):** Genera faltantes de dinero y daña la relación de confianza entre el equipo.
  * **Nivel de riesgo:** $3 \\times 3 = 9$ (Prioridad Media).
* **Control actual:** Sacar el reporte "Z" de la máquina registradora a las 8:00 p.m. y contar todos los billetes y monedas juntos para ver si cuadra.
* **Control propuesto (concreto y verificable):**  
  Implementar dos arqueos intermedios obligatorios al día: uno a las 10:30 a.m. (después de la hora pico del desayuno) y otro a las 2:00 p.m. (después del almuerzo). En una planilla de papel sencilla se anotan las ventas parciales y el efectivo que hay, se saca el excedente de dinero para guardarlo en un buzón cerrado y firman tanto el cajero que entrega como el que recibe.
* **Justificación de la prioridad:** Permite detectar los errores a tiempo y evita que un faltante pequeño se convierta en una bola de nieve al final de la jornada.

---

### Riesgo 4: Caída del sistema de turnos en plena hora pico (RSK-04)

* **Activo afectado:** ACT-03 (Sistema de fichos y pantalla visualizadora de turnos).
* **Amenaza:** Un bajón de luz en el campus, que alguien tropiece y desconecte el cable de la pantalla o que el sistema de números se bloquee electrónicamente.
* **Vulnerabilidad:** La pantalla está conectada directo al tomacorriente de la pared sin ninguna batería de respaldo y el personal no tiene un plan B definido en caso de que el aparato falle.
* **Situación de riesgo y consecuencia:** Si la pantalla se apaga a las 12:15 p.m. cuando el local está lleno, los trabajadores tienen que empezar a gritar números en medio de la bulla de la cafetería. La consecuencia es que los estudiantes no escuchan, reclaman pedidos que no son suyos, la entrega de comida se retrasa y muchos clientes deciden irse sin comprar por el desespero de la fila.
* **Evaluación:**
  * **Probabilidad (3):** Es factible que ocurran apagones momentáneos en la universidad o que los cables se desconecten con el movimiento del local.
  * **Impacto (3):** Provoca un colapso operativo inmediato en el momento en que más dinero entra a la cafetería.
  * **Nivel de riesgo:** $3 \\times 3 = 9$ (Prioridad Media).
* **Control actual:** No tienen un plan; simplemente improvisan gritando más duro para hacerse escuchar.
* **Control propuesto (concreto y verificable):**  
  1. Conectar la pantalla a una pequeña unidad UPS (regulador con batería) que brinde al menos 20 minutos de energía si la luz se corta.  
  2. Pegar detrás del mostrador un tablero acrílico borrable y tener fichos de dos colores distintos: si la pantalla falla, se pasa de inmediato al tablero manual anotando los números con marcador visible.
* **Justificación de la prioridad:** Este control asegura que la cafetería no deje de vender ni colapse el servicio cuando más clientes tiene en el mostrador.

---

### Riesgo 5: Fallas no detectadas en el sistema de cámaras CCTV (RSK-05)

* **Activo afectado:** ACT-05 (Sistema de cámaras de seguridad y grabador DVR).
* **Amenaza:** Que el disco duro del grabador se llene y deje de guardar videos, que se queme por el calor o que la fecha y hora se desconfiguren por microcortes de energía.
* **Vulnerabilidad:** Nadie inspecciona técnicamente el DVR; los empleados ven que las cámaras dan imagen en una pantalla en vivo y asumen falsamente que todo se está grabando correctamente.
* **Situación de riesgo y consecuencia:** Si llega a ocurrir un robo en la caja, se pierde mercancía de las bodegas o hay una queja grave de un estudiante y van a buscar el video, descubren que el grabador no guardó nada o que las imágenes están dañadas. La consecuencia es que el negocio queda sin evidencia para saber qué pasó o para poner un denuncio formal.
* **Evaluación:**
  * **Probabilidad (3):** Es muy común que los DVR viejos sigan mostrando imagen en vivo aunque el disco duro interno lleve semanas dañado sin que nadie lo note.
  * **Impacto (2):** No interrumpe la venta de empanadas del día, pero deja desprotegido al negocio ante cualquier conflicto legal o robo.
  * **Nivel de riesgo:** $3 \\times 2 = 6$ (Prioridad Baja).
* **Control actual:** Observar visualmente que las cámaras den imagen en el monitor del local.
* **Control propuesto (concreto y verificable):**  
  Crear una planilla de inspección quincenal donde el administrador entre al menú del DVR, verifique que el disco duro reporte estado 'Saludable', confirme que se puedan reproducir grabaciones de hace 30 días y revise que la hora del video coincida con la hora real, firmando la fecha de revisión.
* **Justificación de la prioridad:** Es un control de soporte que no urge tanto como el dinero de la caja o los pedidos, pero es indispensable para la seguridad del local a largo plazo.

---

## 7. Relación con los Marcos de Auditoría Seleccionados en el Taller 1

Para mantener la coherencia con el primer trabajo entregado en clase, conectamos estos riesgos y controles directamente con los marcos que escogimos:

1. **Relación con ITIL (Gestión del Servicio):**  
   El riesgo de la pantalla de turnos (**RSK-04**) encaja perfectamente con ITIL. ITIL busca que el servicio al usuario nunca se interrumpa. Nuestro control del tablero de contingencia y la mini-UPS es un ejemplo claro de *Gestión de la Continuidad y Gestión de Incidentes*, asegurando que el cliente reciba su comida a tiempo sin importar las fallas técnicas.
2. **Relación con ISO/IEC 27001 (Seguridad de la Información):**  
   Los riesgos del cuaderno (**RSK-01**) y de las transferencias (**RSK-02**) responden a los tres pilares clásicos de ISO 27001:  
   * **Disponibilidad e Integridad:** Las fotos diarias a Google Drive protegen los datos contables para que no se pierdan si el papel se moja.  
   * **Autenticidad:** La notificación oficial en el celular receptor evita que la información de pago sea adulterada.  
   * Por su parte, el control del CCTV (**RSK-05**) cumple con los controles de *Seguridad Física del Entorno* del Anexo A de la norma.
