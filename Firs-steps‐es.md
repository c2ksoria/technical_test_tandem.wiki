# Instalación y Ejecución

Te daré los primeros pasos para que puedas descargar el proyecto dede su repoitorio y puedas ejecutarlo de forma local. 

## Requisitos previos

* Tener node.js y npm instalado

## Instalación
Desde consola debes ejecutar las siguientes instrucciones:

* 1 - Posicionarte desde consola en alguna carpeta donde desees descargar el código:

``` cd Carpeta Destino```

* 2 - Clonar Repositorio:

```git clone https://github.com/c2ksoria/technical_test_tandem.git```

* 3 - Instalar las dependencias con node:

```npm install```

* 4 - Ejecutar el proyecto con el cript de desarrollo

```
   cd technical_test_tandem:
   npm run dev
```
En este punto deberías ver una pantalla similar a esta:
![image](https://github.com/user-attachments/assets/a3714426-214a-4d97-b1f8-222f4f45a3f4)

* 5 - Ahora debes acceder a la url del navegador de tu confianza para observar la aplicación:
Deberías ver esta pantalla

![image](https://github.com/user-attachments/assets/0ceebfba-1ff3-4d2a-98ee-0da0341e4b0b)

# Primeros pasos:

Las partes principales de la pantalla son:

### Espacio de formulario:
Es la mitad izquierda de la pantalla está dedicada a la creación del formulario dinámico. Siempre al inicio podrás ver un spinner en lugar del formulario, hasta que la configuración del formulario sea guardado en memoria (con el botón de guardar).

### Espacio de Edición:
Es la mitad derecha de la pantalla, en él encontrarás el Editor de JSON con su respectivo input para cargar archivos JSON y el botón de Validar.

``src/data`` 

Ahora ya puedes crear formularios desde el "Editor de JSON", pero te recomiendo que subas al Editor de JSON alguno de los que ya están almacenados en la siguiente carpeta:

[Data Folder](https://github.com/c2ksoria/technical_test_tandem/tree/main/src/data)

Sugiero Cargar el archivo data.json (que es el archivo que viene en la prueba técnica), ya que luego de la carga y se realiza una validación de "estructura de JSON" válida, que habilita ahora al botón de "Guardar".

![image](https://github.com/user-attachments/assets/d9f3e957-a936-4503-b58c-6cb3ca878fe2)

Una vez que el botón de "Guardar" se ha presionado, ya es visible el formulario (y desaparece el spinner):

![image](https://github.com/user-attachments/assets/17d83a37-eae5-4488-95d8-bc31c071d63e)

Ahora ya puedes testear todas las validaciones: las de cada campo del formulario y las generales; o globales de "todo" el formulario. Ambas deben cumplir con el formato de cada una.

Existe un pequeño panel de mensajes de tipo Alert, que avisan de diferentes situaciones cuando el botón "Enviar" es pulsado. En el caso de que el formulario posea errores, se mostrará en color Rojo y deberás completar o corregir los campos faltantes, según el mensaje. Si todos los campos paan las validaciones individuales y globales, el fondeo del mensaje cambia de color a Verde indicando que todos lo datos han pasado la validaciones.

![image](https://github.com/user-attachments/assets/1557dd99-005a-490e-a8b9-e4d95d96340d)


