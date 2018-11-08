# Especificación de los Servicios

Los servicios disponibles son los siguientes:

* EnviarMensaje
* CalcularPedido

### EnviarMensaje 
Regresa el parametro de entrada, por lo tanto requiere un parametro de entrada.

Ejemplo para probar el servicio:

`curl -X POST http://localhost:5000/Services.asmx -H "Content-Type: application/xml" -d "<s:Envelope xmlns:s=\"http://www.w3.org/2003/05/soap-envelope\"><s:Body><EnviarMensaje xmlns=\"http://tempuri.org/\"><mensaje>hola</mensaje></EnviarMensaje></s:Body></s:Envelope>"`

Dado que es un servicios SOAP el cabecero "Content-Type: application/xml" es necesario, ademas de requerir enviar la petición con metodo POST y con cuerpo:

```xml
<s:Envelope xmlns:s="http://www.w3.org/2003/05/soap-envelope">
    <s:Body>
        <EnviarMensaje xmlns="http://tempuri.org/">
            <mensaje>hola</mensaje>
        </EnviarMensaje>
    </s:Body>
</s:Envelope>
```
La respuesta:

```xml
<?xml version="1.0" encoding="utf-8"?>
<s:Envelope xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:s="http://www.w3.org/2003/05/soap-envelope">
    <s:Body>
        <EnviarMensajeResponse xmlns="http://tempuri.org/">
            <EnviarMensajeResult>hola</EnviarMensajeResult>
        </EnviarMensajeResponse>
    </s:Body>
</s:Envelope>
```

### CalcularPedido
Calcula los impuestos considerando un 16% de iva de un listado de productos proporcionado, ademas de calcular el subtotal (sin iva) y total (con iva).

Considerando que el producto tiene un precio y la cantidad, se debe calcular el subtotal multiplicando estos (cantidad * precio), calcular su impuesto (cantidad * precio * .16), y finalmente realizar la sumatoria de todos los productos para calcular el total.

Ejemplo para probar el servicio:

`curl -X POST  http://localhost:5000/Services.asmx -H "Content-Type: application/xml" -d "<s:Envelope xmlns:s=\"http://www.w3.org/2003/05/soap-envelope\"><s:Body><CalcularPedido  xmlns=\"http://tempuri.org/\"><inputModel><Productos><Producto><Cantidad>10</Cantidad><NombreProducto>Coca Cola</NombreProducto><PrecioUnitario>12.7</PrecioUnitario></Producto><Producto><Cantidad>5</Cantidad><NombreProducto>Pepsi</NombreProducto><PrecioUnitario>12</PrecioUnitario></Producto></Productos></inputModel></CalcularPedido></s:Body></s:Envelope>"`

Como ya comentamos en el anterior servicio es necesario el cabecero "Content-Type: application/xml", ademas de requerir enviar la petición con metodo POST, y en este caso el cuerpo sería:

```xml
<s:Envelope xmlns:s="http://www.w3.org/2003/05/soap-envelope">
    <s:Body>
        <CalcularPedido xmlns="http://tempuri.org/">
            <inputModel>
                <Productos>
                    <Producto>
                        <Cantidad>10</Cantidad>
                        <NombreProducto>Coca Cola</NombreProducto>
                        <PrecioUnitario>12.7</PrecioUnitario>
                    </Producto>
                    <Producto>
                        <Cantidad>5</Cantidad>
                        <NombreProducto>Pepsi</NombreProducto>
                        <PrecioUnitario>12</PrecioUnitario>
                    </Producto>
                </Productos>
            </inputModel>
        </CalcularPedido>
    </s:Body>
</s:Envelope>
```
La respuesta sería:

```xml
<?xml version="1.0" encoding="utf-8"?>
<s:Envelope xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:s="http://www.w3.org/2003/05/soap-envelope">
    <s:Body>
        <CalcularPedidoResponse xmlns="http://tempuri.org/">
            <CalcularPedidoResult xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:xsd="http://www.w3.org/2001/XMLSchema">
                <Impuestos>29.92</Impuestos>
                <SubTotal>187.0</SubTotal>
                <Total>216.92</Total>
            </CalcularPedidoResult>
        </CalcularPedidoResponse>
    </s:Body>
</s:Envelope>
```