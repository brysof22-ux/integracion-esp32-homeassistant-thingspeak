
# MotorHealth IoT 2.0

## Integración ESP32, Home Assistant y ThingSpeak

**Estudiante:** Bryan Andrés Coronado Montoya
**Programa:** Ingeniería Electrónica
**Asignatura:** Tecnologías de Comunicación Moderna - IE8322
**Institución:** Institución Universitaria de Envigado
**Año:** 2026

## 1. Descripción y objetivo

El proyecto tiene como objetivo integrar el sistema MotorHealth IoT 2.0 con ThingSpeak mediante solicitudes HTTP POST, utilizando Home Assistant como intermediario para transmitir, almacenar y visualizar mediciones de corriente RMS en la nube.

## 2. Componentes utilizados

- ESP32.
- Sensor de corriente SCT.
- Convertidor ADS1115.
- ESPHome.
- Home Assistant.
- Docker y WSL Ubuntu.
- ThingSpeak.

## 3. Arquitectura del sistema

```mermaid
flowchart LR
    A[Sensor SCT] --> B[ADS1115]
    B --> C[ESP32 / ESPHome]
    C --> D[Home Assistant]
    D -->|HTTP POST| E[ThingSpeak]
    E --> F[Datos históricos]
```

## 4. Implementación

1. Configuración del ESP32 mediante ESPHome para adquirir la corriente RMS.
2. Integración del dispositivo con Home Assistant.
3. Creación del canal MotorHealth_FINAL en ThingSpeak.
4. Configuración del REST Command mediante archivos YAML.
5. Creación de una automatización para enviar datos cada 30 segundos.
6. Creación de un script para realizar envíos manuales.
7. Validación de la recepción y visualización de datos en ThingSpeak.

## 5. Configuración de la comunicación

| Parámetro | Valor             |
| ---------- | ----------------- |
| Canal      | MotorHealth_FINAL |
| Channel ID | 3610127           |
| Variable   | Corriente RMS (A) |
| Campo      | Field 1           |
| Método    | HTTP POST         |
| Intervalo  | 30 segundos       |
| Acceso     | Privado           |

**Entidad de Home Assistant:**

`sensor.motorhealth_esp_corriente_rms`

**Endpoint:**

`https://api.thingspeak.com/update`

**Ejemplo del payload:**

```text
field1=0.184
```

Las credenciales se almacenan mediante `secrets.yaml`.

## 6. Resultados

Se verificó la comunicación entre Home Assistant y ThingSpeak mediante una respuesta exitosa del servidor:

```yaml
content: '1'
status: 200
```

Posteriormente, se comprobó el almacenamiento automático de múltiples mediciones de corriente RMS y su visualización gráfica con marcas temporales.

## 7. Estructura del repositorio

| Carpeta        | Contenido                                |
| -------------- | ---------------------------------------- |
| ESPHome        | Configuración del ESP32 y sensores      |
| HOME_ASSISTANT | Automatizaciones, scripts y REST Command |
| THINGSPEAK     | Configuración del canal y capturas      |
| EVIDENCIAS     | Pruebas de funcionamiento                |

## 8. Acceso a ThingSpeak

[Canal MotorHealth_FINAL](https://thingspeak.mathworks.com/channels/3610127)

La Read API Key se proporciona directamente al docente para la validación del canal privado.

## 9. Conclusión

Se logró integrar el ESP32, Home Assistant y ThingSpeak mediante HTTP POST, permitiendo la transmisión automática, el almacenamiento y la visualización histórica de las mediciones de corriente RMS en la nube.
