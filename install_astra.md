#!/bin/bash

# Actualizar la lista de paquetes
sudo apt update

# Instalar curl (si no está instalado)
sudo apt install -y curl

# Descargar ASTRA
sudo curl -Lo /usr/bin/astra https://cesbo.com/astra-latest

# Dar permisos de ejecución a ASTRA
sudo chmod +x /usr/bin/astra

# Crear el directorio para la licencia y los archivos de configuración
sudo mkdir -p /etc/astra

echo "ASTRA ha sido instalado y configurado. Ahora debes colocar tu archivo de licencia y configurar ASTRA en /etc/astra."
