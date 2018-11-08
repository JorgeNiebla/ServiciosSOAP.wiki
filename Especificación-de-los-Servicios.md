# Especificación de los Servicios

Los servicios disponibles son los siguientes:

* EnviarMensaje
* CalcularPedido

### EnviarMensaje 
Requiere un mensaje como parametro de entrada y regresa el mismo mensaje.

Un ejemplo para probar el servicio:

`curl -X POST http://localhost:5000/Services.asmx -H "Content-Type: application/xml" -d "<s:Envelope xmlns:s=\"http://www.w3.org/2003/05/soap-envelope\"><s:Body><EnviarMensaje xmlns=\"http://tempuri.org/\"><mensaje>hola</mensaje></EnviarMensaje></s:Body></s:Envelope>"`

Dado que es un servicios SOAP el cabecero "Content-Type: application/xml" es necesario, ademas de requerir enviarse con metodo POST y con cuerpo:

```xml
<s:Envelope xmlns:s="http://www.w3.org/2003/05/soap-envelope">
    <s:Body>
        <EnviarMensaje xmlns="http://tempuri.org/">
            <mensaje>hola</mensaje>
        </EnviarMensaje>
    </s:Body>
</s:Envelope>
```
### CalcularPedido
