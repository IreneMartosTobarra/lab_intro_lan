# Laboratorio de Introducción a LAN y Captura de Tráfico

Este proyecto contiene los archivos de un laboratorio práctico donde se realizaron las siguientes acciones:

1. Captura de tráfico HTTP local usando Wireshark.
2. Escaneo de puertos abiertos en localhost usando Nmap.
3. Filtrado de tráfico HTTP en Wireshark para identificar paquetes relevantes.
4. Evidencia visual del tráfico y resultados mediante capturas de pantalla.

## Contenido de las carpetas

- `outputs/` → Contiene la captura `.pcap` de Wireshark y el resultado del scan `scan_result.txt`.
- `screenshots/` → Contiene las capturas de pantalla de Wireshark y del archivo de resultados.

## Notas

- Se usó la interfaz de loopback para capturar tráfico local.
- El puerto 8000 se utilizó para probar tráfico HTTP generado desde PowerShell.