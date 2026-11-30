
# Amazon API Gateway - SmartPark

## 1. Objetivo

Implementar un punto de entrada público mediante Amazon API Gateway para acceder a los microservicios de SmartPark desplegados en AWS EC2 mediante Docker Swarm.

## 2. Arquitectura implementada

Cliente externo (Postman)
    |
    v
Amazon API Gateway (HTTPS)
    |
    v
Nginx - EC2 (HTTP, puerto 80)
    |
    v
Docker Swarm - Red Overlay
    |
    +-- ms-usuario
    +-- ms-vehiculo
    +-- ms-notificacion
    +-- ms-ubicacion
    +-- ms-estacionamiento
            |
            v
        Amazon SQS
            |
            v
        AWS Lambda
            |
            v
        Amazon CloudWatch

Cada microservicio dispone de su propia base de datos MySQL.

## 3. Configuración de Amazon API Gateway

- Nombre: smartpark-api-gateway
- Tipo: HTTP API
- Región: us-east-1
- Stage: $default
- Despliegue automático: habilitado
- Integración: HTTP hacia EC2
- Puerto del backend desplegado: 80

URL pública:

https://2y5yvh0x6e.execute-api.us-east-1.amazonaws.com

## 4. Configuración de rutas

| Método | Ruta |
|---|---|
| ANY | /api/{proxy+} |
| POST | /auth/login |

En ambas integraciones se configuró el siguiente mapeo de parámetros:

- Parámetro: path
- Tipo: Sobrescribir
- Valor: $request.path

Esta configuración permite conservar la ruta original de la solicitud al enviarla hacia Nginx.

## 5. Endpoints disponibles

| Método | Endpoint |
|---|---|
| POST | /auth/login |
| GET | /api/usuarios |
| GET | /api/vehiculos |
| POST | /api/vehiculos |
| GET | /api/estacionamientos |
| POST | /api/estacionamientos |
| POST | /api/estacionamientos/{id}/asignar |
| GET | /api/asignaciones |
| GET | /api/notificaciones |
| GET | /api/zonas |
| GET | /api/ubicaciones |

## 6. Autenticación JWT

Nginx conserva y reenvía el encabezado Authorization hacia los microservicios.

El microservicio de usuarios valida el token JWT.

Pruebas realizadas:

- Consulta de usuarios sin token: HTTP 401.
- Inicio de sesión con credenciales válidas: HTTP 200.
- Consulta de usuarios con token válido: HTTP 200.

## 7. Prueba de integración completa

Fecha: 28 de noviembre de 2026, hora de Chile.

Se realizaron solicitudes externas utilizando la URL HTTPS de Amazon API Gateway.

| Operación | Resultado |
|---|---|
| Crear vehículo IJKL56 | HTTP 200 |
| Crear estacionamiento A-03 | HTTP 200 |
| Asignar estacionamiento | HTTP 200 |
| Consultar asignaciones | HTTP 200 |
| Consultar notificaciones | HTTP 200 |
| Publicar mensaje en Amazon SQS | Correcto |
| Procesar mensaje mediante Lambda | Correcto |
| Registrar evento en CloudWatch | Correcto |

El estacionamiento cambió de DISPONIBLE a OCUPADO y se generó una notificación automática.

## 8. Trazabilidad del evento

Datos comprobados en los registros del productor Java y AWS Lambda:

- Evento: ESTACIONAMIENTO_ASIGNADO
- ID de asignación: 3
- messageId: 224e66a4-f844-414a-9083-8c5f0646bfb7
- pruebaId: 69ce586a-6ec1-41d4-8055-fec5761120b0
- Acción: MENSAJE_RECIBIDO
- Duración de Lambda: 2.33 ms

Se verificó la coincidencia de ambos identificadores entre el productor y el consumidor.

Después del procesamiento, la cola SQS presentó cero mensajes disponibles y cero mensajes en procesamiento.

## 9. Reinicio del laboratorio AWS

Al detener y volver a iniciar las instancias EC2, la dirección IPv4 pública del manager puede cambiar.

Para recuperar el acceso:

1. Iniciar el laboratorio AWS Academy.
2. Verificar que manager y worker estén en ejecución.
3. Obtener la nueva dirección IPv4 pública del manager.
4. Ingresar a Amazon API Gateway.
5. Seleccionar smartpark-api-gateway.
6. Ingresar a Integraciones.
7. Actualizar la dirección HTTP de ambas integraciones.
8. Conservar el mapeo path con valor $request.path.
9. Verificar el acceso mediante la URL pública HTTPS.

La URL de Amazon API Gateway se mantiene mientras se conserve la misma API.

## 10. Verificación de Docker Swarm

Ejecutar en la terminal EC2 del manager:

```bash
sudo docker node ls
sudo docker stack services smartpark
sudo docker ps --filter name=smartpark-gateway
```

Se debe comprobar que ambos nodos estén disponibles y que los servicios tengan sus réplicas operativas.

## 11. Verificación de Lambda

Antes de realizar las pruebas de integración, verificar que el desencadenador SQS de la función smartpark-receptor-asignaciones esté habilitado.

Durante las pruebas se detectó que el desencadenador estaba desactivado.

Amazon SQS conservó el mensaje pendiente hasta que se habilitó nuevamente el desencadenador.

No fue necesario repetir la asignación ni eliminar mensajes de la cola.

La causa de la desactivación no ha sido confirmada.

## 12. Verificación de registros

Productor Java:

```bash
sudo docker service logs --since 30m smartpark_ms-estacionamiento 2>&1 | grep -E 'ENVIADO|Error al enviar|SQS'
```

Consumidor Lambda:

```bash
aws logs tail /aws/lambda/smartpark-receptor-asignaciones --since 30m --region us-east-1
```

Comparar messageId y pruebaId para comprobar la trazabilidad del evento.

## 13. Seguridad y limitaciones

- El cliente accede mediante HTTPS a Amazon API Gateway.
- La comunicación entre Amazon API Gateway y Nginx utiliza HTTP.
- Los puertos individuales de los microservicios y bases de datos no están publicados en Docker Swarm.
- Los puertos internos de Swarm están restringidos al grupo de seguridad correspondiente.
- La validación JWT se realiza en el microservicio de usuarios.
- El puerto 80 de EC2 permanece público para permitir la integración HTTP.
- El puerto 22 permanece público para mantener el despliegue SSH desde GitHub Actions.
- La exposición pública de estos puertos constituye una limitación de seguridad del entorno de laboratorio.
- El acceso directo a Nginx todavía es posible.
- La configuración de Amazon API Gateway se realizó manualmente desde la consola AWS.

El archivo docker-compose.gateway.yml del repositorio publica el puerto 8080, mientras que el contenedor actualmente desplegado en EC2 utiliza el puerto 80. Esta diferencia debe considerarse al realizar un nuevo despliegue.

## 14. Adaptación de la arquitectura

La arquitectura implementada utiliza Amazon API Gateway como punto de entrada público y Nginx como gateway interno.

A diferencia de la arquitectura de referencia del laboratorio, que utiliza Spring Cloud Gateway y Eureka, SmartPark utiliza Nginx y la resolución de servicios mediante la red interna de Docker Swarm.

Esta adaptación permite reutilizar la infraestructura existente del proyecto y mantener la comunicación entre los cinco microservicios.

## 15. Resultado

Se verificó satisfactoriamente el flujo integral:

Solicitud externa HTTPS → Amazon API Gateway → Nginx → Microservicio Estacionamiento → Amazon SQS → AWS Lambda → Amazon CloudWatch.

La integración permite comprobar la comunicación entre microservicios, el procesamiento asíncrono de eventos y la trazabilidad mediante servicios administrados de AWS.
