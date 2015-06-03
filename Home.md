## Configurar tp-arqui en MACOS.

* brew install nasm

* brew install qemu

* brew tap homebrew/versions

* brew install libmpc08

* brew install mpfr

Crear el alias de libmpc:

* cd /usr/local/Cellar/libmpc08/0.8.1/lib

* ln libmpc.2.dylib /usr/local/lib

Descargar Cross64.zip

Modificar set-variables.sh para apuntar al correcto compilador.