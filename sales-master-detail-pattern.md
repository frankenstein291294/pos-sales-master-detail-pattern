Perfecto, voy directo al grano.

---

## 🚨 Debilidades de tu diseño actual (1 tabla)

| # | Debilidad | Ejemplo concreto |
|---|---|---|
| 1 | **Datos de venta duplicados en N filas** | Cliente, fecha, vendedor, método de pago se repiten por cada producto |
| 2 | **Toda operación de "venta" toca N filas** | Cancelar = `UPDATE` a todas. Corregir cliente = `UPDATE` a todas. Cambiar fecha = `UPDATE` a todas. |
| 3 | **El `total` vive en una fila "especial"** | Si esa fila se borra, el total desaparece. Si se agrega producto, hay que recalcular "dónde va". |
| 4 | **Reportes de venta necesitan `DISTINCT` / `GROUP BY`** | `COUNT(DISTINCT number_sale)`, `AVG(total) GROUP BY number_sale` — cada query de venta paga peaje |
| 5 | **`status` se repite en N filas** | Cancelar = marcar N filas. Si una falla, venta inconsistente (unas canceladas, otras no) |
| 6 | **No hay integridad del "todo"** | Nada en la BD garantiza que las N filas de una venta sean coherentes (mismo cliente, mismo status, mismo total) |
| 7 | **Concurrencia frágil** | Dos cajeros editando la misma venta → ¿quién es "el último" en actualizar? Carrera |

**El síntoma que ya viviste**: "he tenido que parchear secciones para que funcione". Eso es exactamente lo que pasa cuando un dato de cabecera está repetido — cada nueva feature tiene que acordarse de actualizar N filas, y alguna se olvida.

---

## ✅ La forma correcta (idea general, sin detalle)

**Dos tablas, no una.**

```
sales_headers (1 fila por venta)
├── id_sale
├── number_sale (o id_sale autoincremental)
├── id_client
├── id_user
├── sale_date
├── subtotal
├── discount
├── total
├── payment_method
└── status

sale_items (1 fila por producto vendido)
├── id_sale_item
├── id_sale        ← FK a sales_headers
├── id_product
├── quantity
├── unit_price     ← precio al momento de la venta
└── subtotal
```

**La idea central en 3 frases:**

1. **La venta vive en `sales_headers`** (1 fila). El producto vive en `sale_items` (N filas). El `id_sale` las une.
2. **Operaciones de "venta" = 1 fila** (`UPDATE sales_headers SET status='cancelled' WHERE id_sale=1`). Operaciones de "producto" = 1 fila del detalle.
3. **`total` es una columna de `sales_headers`, no de las líneas**. No hay "fila del total". No hay `SUM` para reconstruir. No hay `DISTINCT`.

---

## 🎯 Cómo se ve tu caso en cada tabla

**Venta #1** (iPhone + funda x2 + mica):

```
sales_headers (1 fila):
id_sale | id_client | id_user | sale_date | total  | status
1       | 5         | 2       | 2026-...  | 15650  | completed

sale_items (3 filas):
id_sale | id_product | quantity | unit_price | subtotal
1       | 42         | 1        | 15000      | 15000
1       | 87         | 2        | 250        | 500
1       | 103        | 1        | 150        | 150
```

**Cancelar**: `UPDATE sales_headers SET status='cancelled' WHERE id_sale=1` → **1 fila**.
**Ventas del día**: `SELECT COUNT(*) FROM sales_headers WHERE DATE(sale_date)=CURDATE()` → **sin DISTINCT**.
**Ticket promedio**: `SELECT AVG(total) FROM sales_headers` → **sin GROUP BY**.
**Producto más vendido**: `SELECT id_product, SUM(quantity) FROM sale_items GROUP BY id_product ORDER BY 2 DESC` → **JOIN limpio**.

---

## 📋 En una tabla

| | Tu diseño | Correcto |
|---|---|---|
| **Estructura** | 1 tabla (`sales`) | 2 tablas (`sales_headers` + `sale_items`) |
| **Una venta es** | N filas agrupadas por `number_sale` | 1 fila de cabecera + N líneas |
| **Total** | `SUM(total)` con el valor en una fila especial | Columna `total` en la cabecera (1 fila) |
| **Cancelar** | `UPDATE` a N filas | `UPDATE` a 1 fila |
| **Editar cliente/fecha** | `UPDATE` a N filas | `UPDATE` a 1 fila |
| **Contar ventas** | `COUNT(DISTINCT number_sale)` | `COUNT(*)` |
| **Ticket promedio** | `AVG(total) GROUP BY number_sale` | `AVG(total)` |
| **Integridad de la venta** | Nada la garantiza | El `id_sale` la garantiza por diseño |

---

## 🧠 Por qué "se siente" bien tu diseño y por qué falla

Tu diseño es **intuitivo**: "si la venta tiene productos, cada producto es una fila de la venta". Es lo primero que todos hacemos. Funciona para **ventas simples, sin cancelaciones, sin ediciones, sin reportes financieros**.

Falla cuando aparecen **operaciones sobre la venta como unidad** (cancelar, editar, devolver) o **reportes sobre ventas** (no sobre productos). Ahí es donde el `DISTINCT` y el `UPDATE` a N filas se vuelven peaje en cada feature nueva. Y de ahí los "parches" que mencionas.

**La regla mental**: si algo aplica a **la venta** (cliente, fecha, total, status, pago), va en la **cabecera**. Si aplica a **un producto dentro de la venta** (cantidad, precio, descuento por línea), va en la **línea**.

---

## 🛠️ Cuando quieras migrar

Es un refactor **grande** (rompe el código de ventas, reportes, cancelaciones). Pero se hace **una sola vez** y después todo es más simple. Cuando llegue el momento:

1. Crear `sales_headers` y `sale_items`
2. Migrar datos (agrupar por `number_sale` → cabecera; cada fila actual → línea)
3. Reescribir el INSERT de ventas (2 INSERT: cabecera + batch de líneas)
4. Actualizar reportes (quitar `DISTINCT`/`GROUP BY number_sale`)
5. Actualizar cancelaciones (1 UPDATE a cabecera)

**No es urgente ahora**. Tu sistema funciona. Pero cuando agregues devoluciones, notas de crédito, o reportes financieros serios, migrar te va a ahorrar **mucho** de eso que ya has "parcheado".

---

## 🎯 En una frase

> **La venta es una entidad, no una agrupación de filas.** Trátala como una tabla (cabecera) y sus productos como otra (detalle). El `total`, el `status`, el cliente y la fecha viven en **un solo lugar**: la cabecera.

Cuando quieras entrar al detalle de la migración, aquí estaré. Por ahora, ya tienes la idea: **1 venta = 1 cabecera + N líneas**.




Claro, la idea en 4 pasos:

### 🔑 El concepto clave: **necesitas el `id_sale` antes de insertar las líneas**

No puedes insertar `sale_items` sin saber a qué venta pertenecen. Entonces el orden es:

```
1. INSERT en sales_headers       → obtienes el id_sale (autoincremental)
2. INSERT en sale_items (N filas) usando ese id_sale
```

### 🐘 Paso 1: insertar la cabecera y obtener su ID

```php
// 1. INSERT de la cabecera
$query = "INSERT INTO sales_headers 
          (id_client, id_user, sale_date, total, payment_method, status)
          VALUES ($idClient, $idUser, NOW(), $total, '$paymentMethod', 'completed')";
Queries::customizedQuery($query);

// 2. OBTENER el id_sale recién creado
$idSale = $pdo->lastInsertId();   // 👈 esto es lo clave
```

**`lastInsertId()`** (o `mysqli_insert_id()`) te devuelve el ID autoincremental de la fila que acabas de insertar. **Solo funciona en la misma conexión**, inmediatamente después del `INSERT`.

> Si tu clase `Queries` no expone el `lastInsertId`, tienes que añadirlo (o hacer `SELECT LAST_INSERT_ID()` justo después).

### 🐘 Paso 2: insertar las N líneas con ese `id_sale`

```php
// Por cada producto en el carrito
foreach ($cartItems as $item) {
    $idProduct  = (int)$item['id_product'];
    $quantity   = (int)$item['quantity'];
    $unitPrice  = (float)$item['unit_price'];   // snapshot del precio al momento
    $subtotal   = $quantity * $unitPrice;

    $query = "INSERT INTO sale_items 
              (id_sale, id_product, quantity, unit_price, subtotal)
              VALUES ($idSale, $idProduct, $quantity, $unitPrice, $subtotal)";
    Queries::customizedQuery($query);
}
```

**O en un solo INSERT múltiple** (más eficiente):

```php
$values = [];
foreach ($cartItems as $item) {
    $values[] = "($idSale, {$item['id_product']}, {$item['quantity']}, 
                 {$item['unit_price']}, " . ($item['quantity'] * $item['unit_price']) . ")";
}

$query = "INSERT INTO sale_items 
          (id_sale, id_product, quantity, unit_price, subtotal)
          VALUES " . implode(',', $values);
Queries::customizedQuery($query);
```

### 🧩 El flujo completo (resumido)

```
Carrito: [producto 42 (x1, 15000), producto 87 (x2, 250), producto 103 (x1, 150)]

1. Calcular total = 15650

2. INSERT sales_headers → id_sale = 1

3. INSERT sale_items (3 filas):
   (1, 42, 1, 15000, 15000)
   (1, 87, 2, 250, 500)
   (1, 103, 1, 150, 150)

4. (Opcional) INSERT en products → UPDATE stock
```

### ⚠️ Los 2 detalles críticos

**1. Transacción (todo o nada)**

Si insertas la cabecera y falla la línea 3 del detalle, **la venta queda huérfana** (cabecera sin productos). Para evitarlo, envuelve todo en una transacción:

```php
$pdo->beginTransaction();
try {
    // INSERT cabecera
    // INSERT líneas
    $pdo->commit();
} catch (Exception $e) {
    $pdo->rollBack();
    // error al usuario
}
```

**Todo se inserta o nada**. Si falla a mitad, se deshace completo.

**2. `unit_price` es snapshot, no referencia**

```php
// ✅ BIEN: guardas el precio actual del producto en el momento de la venta
$unitPrice = $product['price'];   // ej: 15000
// INSERT ... unit_price = 15000

// ❌ MAL: guardas solo el id_product y luego haces JOIN para el precio
// INSERT ... solo id_product → si el precio cambia mañana, pierdes el histórico
```

El `unit_price` se guarda **en la línea**. Si mañana el producto sube a 18000, la venta vieja sigue mostrando 15000. **Esto es lo que hace profesional el diseño**.

### 📋 Resumen visual

| Tabla | Cuándo | Cuántas filas |
|---|---|---|
| `sales_headers` | **Primero** | **1** (la venta) |
| `sale_items` | **Después** | **N** (los productos) |

**Y en el código:**

```
1. beginTransaction()
2. INSERT sales_headers → obtener id_sale
3. INSERT sale_items (usando id_sale)
4. commit()
```

**El `id_sale` es el pegamento.** Sin él, no puedes insertar las líneas. Y `lastInsertId()` es lo que te da el ID antes de las líneas. Es un patrón que vas a usar **cada vez** que tengas master-detail: cabecera → `lastInsertId()` → detalle.

### 💡 Comparación con tu diseño actual

En tu tabla única `sales`:

```
INSERT sales (number_sale, id_product, quantity, price, total, id_client, ...) 
VALUES ('S-001', 42, 1, 15000, 0, 5, ...)
VALUES ('S-001', 87, 2, 250, 0, 5, ...)
VALUES ('S-001', 103, 1, 150, 15650, 5, ...)   ← total en la última
```

**Un solo INSERT con N filas**, donde repites `number_sale`, `id_client`, `id_user`, `sale_date`, etc. en cada fila.

**Con master-detail**: 2 INSERTs, cada uno con sus columnas propias. **No repites nada**. El `id_sale` (autoincremental) es el pegamento, no un `number_sale` repetido. **Y el total está en la cabecera**, 1 sola vez, no en una fila "especial".

---

¿Quieres que te muestre cómo se vería el **SELECT para reconstruir una venta completa** (cabecera + líneas) con JOIN, o cómo se adaptaría tu **código actual de ventas** (el INSERT que ya tienes) a este patrón?
