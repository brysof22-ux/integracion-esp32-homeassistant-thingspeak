
# Configuración de ThingSpeak

## Información del canal

| Parámetro          | Valor             |
| ------------------- | ----------------- |
| Nombre              | MotorHealth_FINAL |
| Channel ID          | 3610127           |
| Acceso              | Privado           |
| Field 1             | Corriente RMS (A) |
| Intervalo de envío | 30 segundos       |
| Método             | HTTP POST         |
| Comunicación       | HTTPS             |

## Configuración de recepción

- Endpoint: https://api.thingspeak.com/update
- Content-Type: application/x-www-form-urlencoded
- Autenticación: encabezado THINGSPEAKAPIKEY.

## Correspondencia de variables

| Entidad Home Assistant               | Campo ThingSpeak |
| ------------------------------------ | ---------------- |
| sensor.motorhealth_esp_corriente_rms | field1           |

## Ejemplo de payload

`field1=0.184`

## Validación

Se comprobó la recepción de datos mediante una respuesta HTTP 200 OK y el almacenamiento de múltiples mediciones de corriente RMS con sus respectivas marcas temporales.

## Acceso al canal

https://thingspeak.mathworks.com/channels/3610127

La Read API Key se proporciona directamente al docente. Las credenciales privadas no se publican en el repositorio.
