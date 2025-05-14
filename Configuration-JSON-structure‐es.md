# Estructura JSON de configuración

La creación de formularios dinámicos requiere de ciertos campos específicos para poder ser visualizado correctamente.

Separaremos las secciones en validaciones de Campos Individuales y validaciones de Campos Globales.

## Requerimiento General

Cualquier archivo que se desee "subir" o "escribir" dentro del "Editor de JSON", debe ser un JSON válido, esto quiere decir justamente que debe cumplir con la estructura de un archivo JSON.

## Requerimientos para Campos Individuales:

Dentro de la conformación de los archivos JSON existen dos campos que deben existir si o si,  son el campo `formTitle` y `fields`, el campo `fields` posee todos la información necesaria para la conformación de todos y cada uno de los campos en el formulario; como así también las validaciones individuales de cada uno de ellos. El campo `formTitle` es el que almacena el título del Formulario.

A continuación se detallan las estructuras de campos de tipo Input que son soportadas por esta aplicación:

### Campo de Tipo Número:
Permite ingresar un número entero.

```
   {
      "name": String,
      "label": String,
      "type": "number",
      "default": Boolean,
      "validations": [Array]
   }
```

Validaciones disponibles: `maxLength`, `minLength` y `required`


### Campo de Tipo Texto:
Permite ingresar texto.

```
   {
      "name": String,
      "label": String,
      "type": "text",
      "default": Boolean,
      "validations": [Array]
    }
```

Validaciones disponible: `maxLength`, `minLength`, `regex` y `required`

### Campo de Tipo "Email":
Permite ingresar texto con formato de email.

```
   {
      "name": String,
      "label": String,
      "type": "email",
      "default": Boolean,
      "validations": [Array]
    }
```

Validaciones disponible: `maxLength`, `minLength`, `regex` y `required`


### Campo de Tipo "Selectable":

```
   {
      "name": String,
      "label": String,
      "type": "email",
      "default": Boolean,
      "options": [Array],
      "validations": [Array]
    }
```

Validaciones disponible: `required`

### Validación de campos:

Validación de tipo `required`:
```
   {
      "type": "required",
      "message": "Mensaje a visualizar si el dato ingresado no cumple con la validación."
   }
```
Validación de tipo `maxLength`:
```
        {
          "type": "maxLength",
          "value": number,
          "message": "Mensaje a visualizar si el dato ingresado no cumple con la validación."
        }
```
Validación de tipo `minLength`:
```
        {
          "type": "minLength",
          "value": number,
          "message": "Mensaje a visualizar si el dato ingresado no cumple con la validación."
        }
```
Validación de tipo `regex`:
```
        {
          "type": "regex",
          "pattern": String,
          "message": "Mensaje a visualizar si el dato ingresado no cumple con la validación."
        }
```

## Requerimientos de Validaciones Generales.
Las validaciones generales solo son procesadas si existe el campo 'formRules` existe en el archivo JSON, por lo tanto no es un requerimiento de validación inicial, pero si es necesario si deseas hacer validaciones más globales o generales para todo el formulario.

A continuación se detallan las estructuras de campos de validaciones generales que pueden ser utilizadas por esta aplicación:

#### Validación de Tipo Rango:
Evalúa si un dato se encuentra dentro de un rango de valores mínimo (`min`) y máximo (`max`), si está dentro de los valores se valida, si no se muestra el mensaje de error personalizado.

```
   {
      "type": "range",
      "field": "edad",
      "min": number, //Valor mínimo permitido  
      "max": number, //Valor máximo permitido
      "message": "Mensaje a visualizar si el dato ingresado no cumple con la validación."
    }
```

#### Validación de Tipo Match Field (Campos Coincidentes):
Evalúa si los datos de un campo "origen" y un campo "destino" son iguales. Si son iguales se confirma la validación, sino se muestra el mensaje de error peronalizado.
```
   {
      "type": "matchField",
      "field": String,   //Nombre del campo que origen de la comparación
      "target": String,   //Nombre del campo que destino de la comparación
      "message": "Mensaje a visualizar si el dato ingresado no cumple con la validación."
   }
```

#### Validación de Dominios Corporativos (Domain):
Evalúa si el dominio de un email ingresado corresponde con los ya preseteados en el Array "allowedDomains", en "field" se debe colocar el campo que se desea validar.

```
{
        "type": "domain",
        "field": String,
        "allowedDomains": [Array],
        "message": "Mensaje a visualizar si el dominio ingresado no cumple con la validación."
      }
```

