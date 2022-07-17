## Formato y metodo

Para la validación de datos usaremos métodos que restrinjan los tipos de datos, de esta forma abordamos el problema de forma estricta con los tipos de datos, reduciendo las pruebas y posibles errores.

## SQL
La base de datos es la responsable de almacenar los datos en formato íntegro y establecido por ella. Como ejemplo tenemos la tabla ```order_product```:


```sql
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

## JavaScript & API
Nuestra API sera la principal responsable de realizar la validacion y filtro de los datos, para esto utilizaremos la libreria de [validacion Yup](https://github.com/jquense/yup), la cual nos permitira validar todo el input del usuario antes de interactuar con la DB.

Junto al ejemplo de SQL, aqui indicamos el formato valido que debe tener la solicitud para que sea procesada
```js
let insertSchema = yup.object().shape({
	order_id: yup.number().positive('El ID debe ser positivo').integer(),
	amount: yup
		.number('Solo puede ingresar numeros')
		.typeError('Debe ingresar un numero')
		.integer('Solo se permiten numeros enteros')
		.positive('La cantidad debe ser positiva')
		.min(1, 'La cantidad minima es de 1 unidad')
		.max(99999, 'La cantidad maxima es de 99.999 unidades')
		.required('Debe indicar una cantidad'),
	price: yup.number().required().positive('El precio debe ser positivo').integer()
});
```
Posteriormente utilizamos el esquema en nuestra ruta API para la validacion 
```js
export async function post({ request, locals, params }) {
	let item = await request.json();

	try {
		await insertSchema.validateSync(item);

		let { rows } = await db.query(
......
```
De esta forma en caso de que el input del usuario no se ajuste al esquema, el bloque try/catch va a arrojar una excpecion que se atrapa y procesa.

Este metodo es utilizado a lo largo de todo el proyecto.
