## Formato y metodo

Para la validación de datos usaremos métodos que restrinjan los tipos de datos, de esta forma abordamos el problema de forma estricta con los tipos de datos, reduciendo las pruebas y posibles errores.

## SQL
La base de datos es la responsable de almacenar los datos en formato íntegro y establecido por ella. Como ejemplo tenemos la tabla ```order_product```:

```
CREATE TABLE "public"."order_product" (
    "order_product_id" bigint DEFAULT nextval('order_product_order_product_id_seq') NOT NULL,
    "product_id" integer NOT NULL,
    "order_id" integer NOT NULL,
    "amount" integer DEFAULT '1' NOT NULL,
    "price" integer NOT NULL,
    CONSTRAINT "order_product_pkey" PRIMARY KEY ("order_product_id"),
    CONSTRAINT "order_amount_positive" CHECK ("amount" > 0),
    CONSTRAINT "order_price_psitive" CHECK ("price" > 0)
) WITH (oids = false);
```
Las restricciones ```"order_amount_positive"``` y ```"order_price_psitive"``` van a verificar que la cantidad del producto y su precio siempre sean positivos, eliminando cualquier posibilidad de inconsistencia de datos.