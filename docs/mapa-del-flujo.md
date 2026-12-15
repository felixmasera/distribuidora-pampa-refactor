# Mapa del flujo original

Workflow original de Distribuidora Pampa, canal Web. El canal Ventas es idéntico (ver falla 11 del inventario). Cada paso dice qué hace y qué pasa cuando falla o no pasa el control.

1. **Entra el pedido.** El webhook lo recibe y el nodo de normalizar lo deja con los campos ordenados (pedido_id, comercio_id, producto, observaciones). Si alguien tiene acceso a nuestra URL del webhook, puede generar pedidos falsos, descontar stock y generar gastos por IA.

2. **Validación de campos.** Se valida que el pedido traiga los campos obligatorios y que la cantidad sea mayor a 0. Si no pasa, se descarta sin registro y sin aviso.

3. **Comercio.** Se busca el comercio y se chequea que exista y esté activo. Si el comercio no existe o está inactivo, se descarta sin registro y sin aviso.

4. **Stock.** Se consulta el stock, se calcula el nuevo stock y luego se descuenta. Si algo falla luego de estos nodos, el stock se descuenta igual.

5. **Registro.** Se registra el pedido en la tabla pampa_pedidos_trucho. Se registra como confirmado aunque no haya remito.

6. **Aviso interno (Slack).** Se arma un payload para el mensaje vía Slack a depósito y ventas. Si la autorización no es válida, el flujo no falla, pero no avisa a ningún canal. Clave de Slack escrita directo en el nodo.

7. **Remito.** Se arma el payload para emitir el remito. Si el remito falla, se corta toda la ejecución. Los pasos 8 y 9 no corren y nadie recibe un aviso. Se resta el stock y el pedido queda confirmado. Clave de la API escrita en el nodo.

8. **Prioridad con IA.** Se clasifica la prioridad con IA y se guarda. No corre si falla el 7, así que el pedido queda sin prioridad. Además, el texto de observaciones va crudo a la IA, sin ningún control (por verificar). Clave de OpenAI escrita en el nodo.

9. **Último pedido del comercio.** Se actualiza cuándo fue el último pedido del comercio. Tampoco corre si falla el 7, entonces el comercio queda con la fecha de último pedido desactualizada.
