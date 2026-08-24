# Analisis del requerimiento - Ejercicio 001

## Solicitud entendida

Problematica:<br>
Actualmente cafeteria campus maneja el comtrol de sus productos manualmente, el cual causa una perdida de datos y duplicación de datos o datos innecesarios 

Solicitud:
Cafeteria campus solicita nuestros servicios para la creación de una base de datos para un trabajo y control mas efectivo de la empresa. La empresa no solo quiere guardar datos,sino que, tambié desean poder consultar, corregir estados, registrar movimientos.


## Entidades detectadas

Complete esta tabla antes de escribir SQL.

| Entidad | Por que existe | Atributos importantes |
| --- | --- | --- |
| __Productos__ | La tabla productos contendra cada uno de los productos existentes de la cafeteria, para llevar el control del inventario de la cafeteria. | id_producto, nombre_producto, categoria, cantidad, precio.
|
| __Categoria__ | La tabla categoria formara parte de una relación con la tabla productos para poder tener una base de datos normalizada | id_categoria, nombre_categoria. |
|
| __Clientes__ | En la tabla clientes se llevara acabo el registro de cada uno de las personas que realizen pedidos o consuman productos en la cafeteria de Campus | id_cliente, nombre, apellido, email, telefono, dirección |

## Relaciones detectadas

| Relacion | Tipo | Explicacion |
| --- | --- | --- |
| categorias -> productos | 1:N | Una relacion de unos a muchos, ya que una misma categoria puede ser para varios productos pero un producto no pueden contener varias categorias.

## Reglas de negocio

- Regla 1: (Productos) : La cantidad (stock) no debe ser menor a cero y deber contener un stock_minimp de productos.

- Regla 2: (productos): La tabla productos debe tenr relación con la tabla categorias.

## Supuestos

El cliente no especifico si neceitaba llevar un control del stock de los productos.

## Preguntas que responde la base de datos

1. Registro de texto, clientes y productos.
2. Permite realizar consultas y reportes.
