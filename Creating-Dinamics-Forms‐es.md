# Creando un Formulario Dinámico:
Esta pequeña guía te será útil poder crear Formularios Dinámicos con mi App.

## Ubicación en Pantalla
Primero debemos ubicar las dos partes principales de la pantalla; el Espacio de Formulario y el Espacio de Edición:

### Espacio de formulario:
Es la mitad izquierda de la pantalla está dedicada a la creación del formulario dinámico. Siempre al inicio podrás ver un spinner en lugar del formulario, hasta que la configuración del formulario sea guardado en memoria (con el botón de guardar).

### Espacio de Edición:
Es la mitad derecha de la pantalla, en él encontrarás el Editor de JSON con su respectivo input para cargar archivos JSON y el botón de Validar. Una vez que se comprueba que el formulario es Válido, se habilita el Botón Guardar. El botón Guardar hace que el spinner desaparezca y aparezca el formulario; siempre y cuando el formulario cumpla con los requisitos de esta aplicación. Puedes ver más infamación sobre los requisitos en [[Estructura JSON de configuración | Configuration JSON structure‐es]].

![image](https://github.com/user-attachments/assets/ac453546-da52-4c66-bd13-5ecea24fb7c1)


## Creando formularios rápidamente

Ahora ya puedes crear formularios desde el "Editor de JSON", pero te recomiendo que subas al Editor de JSON alguno de los que ya están almacenados en la siguiente carpeta [Data Folder](https://github.com/c2ksoria/technical_test_tandem/tree/main/src/data).

Pasos rápidos:

* Haz click botón "Subir JSON desde tu computadora"
* Buscar alguno de los archivos JSON de la carpeta "data" y subirlo.
* Ahora el nuevo archivo está visible en el "Editor de JSON", puedes hacer los cambios que creas necesarios.
* Debes validar el que el archivo cargado cumpla con los requisitos necesarios: Que sea un JSON válido y que contenga los campos "fileds" y "formTitle". Para ello debes hacer uso del botón "Validar".
* Si la validación es correcta, aparece el botón "Guardar", y luego al pulsarlo aparece el formulario cargado en el "Editor de JSON" de forma dinámica.

Ahora puedes probar todas y cada unas de las validaciones.

## Mensajes de Alerta y Validaciones

En cada una de las pantallas de los espacios "Espacio de Formulario" y el "Espacio de Edición" disponemos de mensajes de alerta, ambos se utilizan en diferentes situaciones. 

El situado en el "Espacio de Edición" es utilizado para:

* Evaluar JSON válido. El mensaje que se muestra es similar al siguiente:
 `El archivo subido no es un JSON válido. Expected ',' or '}' after property value in JSON at position 2372 (line 101 column 1)`
* Evaluar existencia de Campos "fileds" y "formTitle". El mensaje que puedes ver será similar a este:
 `Estructura inválida: Falta el campo "fields"`

El mensaje de alerta en el "Espacio de Formulario" cumple otro tipo de funciones:

* Muestra los mensajes de error de validaciones al intentar enviar cuando existen campos incompletos. Esto sería un alerta General de la aplicación y no es personalizable. Verás el siguiente mensaje: `Por favor corrige los campos indicados.`
* Cuando el formulario es enviado con éxito: `Formulario enviado con éxito.`
* Cuando el formulario ha sido completado con toda las reglas de cada campo y las Generales o Globales, pero hubo un error desde el backend que recibe el formulario. Verás un mensaje similar a este:
 `Error al enviar el formulario. Intenta nuevamente.`
* Cuando no se cumplen las reglas Generales o Globales. Estos mensajes son completamente configurables de forma dinámica. Por ejemplo para el caso de evaluar dos campos de tipo password, el mensaje podría ser el siguiente:
 `Las contraseñas no coinciden.`

A continuación podrás ver diferentes mensajes de alertas:

![image](https://github.com/user-attachments/assets/01c9645f-b1b6-46fd-b5a9-3411c0e2766d)

![image](https://github.com/user-attachments/assets/643194d6-3823-486a-8867-0ddb0ec955ed)

![image](https://github.com/user-attachments/assets/958b84f5-33ad-46de-9937-60bac9acd3ac)

![image](https://github.com/user-attachments/assets/97e2ab46-2af6-4ccd-931d-9015a3b76967)

![image](https://github.com/user-attachments/assets/f21322d2-bdac-4b9c-8c42-a71a45598b50)

![image](https://github.com/user-attachments/assets/f1e5b2ed-7403-4199-b3c8-df7e0dd68209)


