# TONEX Remote (web)

Control remoto por Bluetooth para el pedal TONEX ONE, a través de una placa ESP32-S3 con TonexOneController.

- Abrir: https://luisvarela2622-art.github.io/tonex-remote/
- En iPhone se usa con el navegador **Bluefy** (Safari no permite Bluetooth en páginas web). En Mac o Android, con Chrome.
- Cambia presets y ajusta AMP, EQ, Gate, compresor, modulación, delay y reverb por BLE MIDI. No envía nada al conectar.
- Las luces de la pedalera muestran el estado real del pedal solo con el firmware que tiene el canal de estado (propuesta, todavía sin grabar). Con el firmware actual quedan punteadas.

## Grabador de la placa

- https://luisvarela2622-art.github.io/tonex-remote/grabador.html (Chrome de computadora)
- `firmware/TonexController_N16R8_estado_v1.bin`: TonexOneController V2.0.3.2 (Greg Smith, Apache 2.0) con el parche de canal de estado BLE, compilado con ESP-IDF 5.4.1 para DevKit-C N16R8. Se graba solo en 0x10000, después de un respaldo completo.
- `vendor/esptool-js-0.7.1.js`: esptool-js de Espressif (Apache 2.0).
