# Inventario de fallas — Distribuidora Pampa (sistema original)

Diagnóstico del workflow `distribuidora-pampa-original.json`, recibido tal cual estaba en producción. Fecha del diagnóstico: 2026-12-15.

**Cómo se ordenó:** por daño, no por categoría. Para cada falla se preguntó (1) qué pasa si ocurre, (2) qué tan probable o frecuente es, (3) si alguien se entera cuando ocurre. Una falla silenciosa se considera más grave que una ruidosa, porque se acumula sin que nadie la vea.

**Escala de criticidad:** Crítica, Alta, Media.

**Evidencia:** prueba del 2026-12-15 en n8n local con el pedido `PED-TEST-001` (canal Web, comercio C-001, Lavandina Clasica 1L x5). Resultado observado: el stock bajó de 120 a 115, el pedido quedó en `pampa_pedidos_trucho` con estado `confirmado`, `Emitir Remito` falló, y las ramas de IA, prioridad y último pedido no se ejecutaron.

---

## Fallas confirmadas

### 1. Si falla `Emitir Remito`, la ejecución se corta a la mitad y nadie se entera
- **Criticidad:** Crítica
- **Dónde:** `Emitir Remito (Web/Ventas)` y las ramas que salen de `Registrar Pedido`.
- **Qué pasa:** una caída de la API de facturación alcanza para dejar el pedido a medias: stock descontado, sin remito, sin prioridad, sin último pedido, y sin ningún aviso. Pasa con una sola falla externa y es silenciosa.
- **Cómo se corregirá:** manejo de errores por rama, alerta accionable al canal de operaciones y reintentos con backoff (Pasos 2 y 4).

### 2. El stock se descuenta antes de confirmar el pedido (stock fantasma)
- **Criticidad:** Crítica
- **Dónde:** `Descontar Stock (Web/Ventas)`, que corre antes de `Registrar Pedido` y del remito.
- **Qué pasa:** si algo falla después, el sistema muestra menos mercadería de la que hay. Se rechazan pedidos de productos que sí existen y se dispara reposición innecesaria. Es el síntoma que nombra la consigna.
- **Cómo se corregirá:** mover el descuento a después de confirmar, y devolver el stock si el flujo falla (Paso 2).

### 3. Un pedido enviado dos veces se procesa dos veces
- **Criticidad:** Crítica
- **Dónde:** todo el flujo; no hay ningún control de pedido_id repetido.
- **Qué pasa:** cada envío descuenta stock y registra una fila nueva. En producción puede significar dos remitos y dos entregas de mercadería. Pasa con un doble clic o un reintento por red lenta, y nadie recibe aviso.
- **Evidencia:** prueba del 2026-12-15 enviando PED-TEST-001 dos veces. Lavandina bajó de 120 a 110 y pampa_pedidos_trucho quedó con dos filas idénticas, ambas "confirmado".
- **Cómo se corregirá:** buscar el `pedido_id` en la tabla antes de procesar. Si ya existe, no se vuelve a descontar stock ni a registrar: se responde con el estado del pedido original y se deja registrado el intento duplicado para que Operaciones lo vea (Paso 2).

### 4. Tokens de Slack, OpenAI y facturación escritos dentro de los nodos
- **Criticidad:** Crítica (si fueran reales)
- **Dónde:** nodos HTTP Request, campo `Authorization` (`authentication: none`).
- **Qué pasa:** el repo es público y versionado en Git. Una clave subida queda en el historial aunque se borre después, y hay bots que escanean GitHub buscando claves. Daño posible: gasto en OpenAI, mensajes falsos en Slack, remitos falsos. En este material son ficticios (llevan `FAKE` y `demo`), y se dejan solo para documentar el original.
- **Cómo se corregirá:** credenciales de n8n con permisos mínimos por servicio, ninguna clave en el workflow ni en el repo, y un `.env.example` con nombres sin valores (Paso 3). Si fueran reales, habría que revocarlas y rotarlas.

### 5. El pedido queda con estado `confirmado` aunque no tenga remito
- **Criticidad:** Alta
- **Dónde:** `Registrar Pedido (Web/Ventas)`, que guarda el `estado` fijo en `confirmado`.
- **Qué pasa:** la tabla dice una cosa y la realidad es otra. Un pedido sin remito aparece como confirmado, y quien mire el estado cree que está todo bien.
- **Cómo se corregirá:** un estado que refleje el avance real, por ejemplo `registrado` hasta emitir el remito y recién ahí `confirmado` (Paso 2).

### 6. Los pedidos inválidos o de un comercio inexistente mueren en silencio
- **Criticidad:** Alta
- **Dónde:** salidas *false* de `Validar Campos Obligatorios` y `Validar Cantidad` (no están conectadas a nada), y `Buscar Comercio` cuando no encuentra resultado.
- **Qué pasa:** un pedido sin campos, con cantidad 0 o de un comercio que no existe termina sin registro, sin respuesta y sin aviso. Es el "pedido perdido en silencio" de la consigna. Observado: con la tabla de comercios vacía, el flujo se cortó en `Buscar Comercio` sin ningún error.
- **Cómo se corregirá:** un camino explícito para cada rechazo: registrar el motivo, responder al que envía y avisar a Operaciones (Pasos 2 y 4).

### 7. Un aviso de Slack fallido figura como exitoso
- **Criticidad:** Alta
- **Dónde:** `Avisar Deposito` y `Avisar Ventas` (Web/Ventas).
- **Qué pasa:** Slack respondió con HTTP 200 y el cuerpo `error: invalid_auth`. n8n mira que la llamada HTTP funcione, no lo que contesta Slack, así que el nodo sale verde aunque el aviso no llegó. El depósito no se entera de los pedidos.
- **Cómo se corregirá:** validar el campo `ok` de la respuesta y tratar `ok: false` como error (Paso 4).

### 8. Los webhooks de entrada no tienen autenticación
- **Criticidad:** Alta
- **Dónde:** `Pedido Web` y `Pedido Casilla Ventas` (`authentication: none`).
- **Qué pasa:** quien conozca la URL puede mandar pedidos falsos. El riesgo sube si el endpoint queda expuesto públicamente, por ejemplo con un túnel. Hace falta que alguien descubra la URL.
- **Cómo se corregirá:** autenticación en el webhook (header o credencial) y validación de origen (Paso 3).

### 9. No hay manejo de errores general ni aviso cuando una corrida falla
- **Criticidad:** Alta
- **Dónde:** todo el workflow; no tiene configurado ningún flujo de errores (Error Workflow en Settings está vacío).
- **Qué pasa:** n8n guarda las corridas fallidas en Executions, pero solo las ve quien entra a mirar. Ningún aviso sale a nadie y en la tabla de pedidos no queda ninguna marca de que algo falló. Es la causa de fondo de que las fallas 1, 6 y 7 pasen sin que nadie se entere.
- **Evidencia:** prueba del 2026-12-15. La falla de `Emitir Remito` figura en Executions, pero no llegó ningún aviso a ningún lado ni quedó señal en `pampa_pedidos_trucho`.
- **Cómo se corregirá:** un flujo de errores que avise a Operaciones con un mensaje accionable (qué pedido, qué falló, qué hacer) y sin datos personales, y registro estructurado de cada corrida (Paso 4).

### 10. El webhook responde con un eco y no con el resultado del pedido
- **Criticidad:** Media
- **Dónde:** `Pedido Web` y `Pedido Casilla Ventas` (`responseMode: onReceived`).
- **Qué pasa:** el que envía el pedido recibe lo que mandó, sin saber si se procesó. Con el formulario que reintenta, esto alimenta los duplicados. Además, el eco devuelve los headers y la URL del webhook.
- **Cómo se corregirá:** responder con un resultado explícito (aceptado, rechazado o en revisión) y sin datos internos (Pasos 2 y 4).

### 11. La misma lógica está copiada en dos canales
- **Criticidad:** Media
- **Dónde:** todo el flujo, en el Canal Web y en el Canal Ventas.
- **Qué pasa:** cada arreglo hay que hacerlo dos veces y es fácil que queden distintos. No rompe nada por sí sola, pero multiplica el costo de mantenimiento.
- **Cómo se corregirá:** subflujos compartidos con una responsabilidad cada uno, llamados desde ambos canales (Paso 2).

### 12. El texto libre de `observaciones` entra al modelo sin delimitar y su respuesta se guarda sin validar
- **Criticidad:** Media
- **Dónde:** `Analizar Observaciones IA (Web/Ventas)` y `Actualizar Prioridad Pedido`.
- **Qué pasa:** el campo `observaciones` va como mensaje de usuario, tal cual lo escribió el cliente, sin delimitadores ni aviso de que es un dato y no una instrucción. Lo que responda el modelo se guarda en `prioridad_ia` sin comprobar que sea `alta`, `media` o `baja`. Un texto armado a propósito podría hacer que el pedido pierda su prioridad o que alguien suba la suya. Se modera porque las instrucciones van en un mensaje `system` aparte y porque hace falta que alguien arme el ataque.
- **Evidencia:** lectura de la configuración del nodo (2026-12-15). El comportamiento real del modelo no se pudo probar: con PED-TEST-004 la ejecución se corta antes, en `Emitir Remito`, y la clave de OpenAI es ficticia.
- **Cómo se corregirá:** delimitar el texto del cliente como dato, validar que la respuesta sea una de las tres prioridades y usar `media` por defecto si no lo es (Paso 3). Probar con PED-TEST-004 cuando el flujo llegue a esa rama.

### 13. Se aceptan cantidades con decimales
- **Criticidad:** Media
- **Dónde:** `Validar Cantidad (Web/Ventas)`, que solo controla que la cantidad sea mayor a 0.
- **Qué pasa:** un pedido de 2.5 unidades pasa como válido. Puede terminar en un remito con una cantidad que no se puede entregar y en un stock con decimales.
- **Evidencia:** lectura de la configuración del nodo, detectado durante el refactor (2026-12-30).
- **Cómo se corregirá:** exigir que la cantidad sea un número entero (corregido en `validar-pedido`).


---