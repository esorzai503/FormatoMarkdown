<!-- Hecho por Elisabet Soria Zaitseva -->
# Formato Markdown
## Índice
### 1. [Introducción](#1-qué-es-markdown)
---
### 2.  [Descrición](#2-descripción-general)
---
### 3.  [Encabezados](#3-encabezados)
---
### 4. [Listas](#4-listas-ordenadas-y-desordenadas)
---
1. [Ordenadas](#41-listas-ordenadas)
2. [Desordenadas](#42-listas-desordenadas)
---
### 5.  [Cambios tipográficos](#4-cambios-tipográficos)
---
### 6. [Bloques](#citas-en-bloque)
---
1. [Varios párrafos](#51-citas-en-bloque-con-varios-párrafos)
2. [Anidadas](#52-citas-en-bloque-anidadas)
3. [Otros elementos](#53-citas-en-bloque-con-otros-elementos)

# 1. ¿Qué es Markdown?
Markdown es un lenguaje de marcado ligero que permite añadir elementos de formato a documentos de texto sin formato. Creado por ***John Gruber*** en 2004, Markdown es actualmente uno de los lenguajes de marcado más populares del mundo.

![Logo de MarkDown](/FormatoMarkdown.png)
---

Usar Markdown es diferente a usar un editor **WYSIWYG** . En una aplicación como Microsoft Word, se pulsan botones para dar formato a palabras y frases, y los cambios son visibles inmediatamente. Con Markdown no es así. Al crear un archivo con formato Markdown, se añade sintaxis Markdown al texto para indicar qué palabras y frases deben verse diferentes.

Puede llevar un tiempo acostumbrarse a ver la sintaxis de Markdown en el texto, especialmente si está acostumbrado a las aplicaciones WYSIWYG. La siguiente captura de pantalla muestra un archivo Markdown en el editor de texto de [Visual Studio Code](https://www.markdownguide.org/tools/vscode/) .

[![Imagen de Wikipedia](/Wikipedia.png)](https://en.wikipedia.org/wiki/Markdown)

[Para más información acceder aquí a la Wikipedia :smile:](https://en.wikipedia.org/wiki/Markdown)
---

# 2. Descripción general

Casi todas las aplicaciones *Markdown* admiten la sintaxis básica descrita en el documento de diseño original de *Markdown*. Existen pequeñas variaciones y discrepancias entre los procesadores *Markdown*; estas se indican en línea siempre que es posible.

# 3. Encabezados

Para crear un encabezado, agregue signos de número ( #) antes de una palabra o frase. El número de signos de número que use debe corresponder al nivel del encabezado. Estos son los distintos niveles de encabezado:

# Nivel de encabezado 1

## Nivel de encabezado 2

### Nivel de encabezado 3

#### Nivel de encabezado 4

##### Nivel de encabezado 5

###### Nivel de encabezado 6

# 4. Listas ordenadas y desordenadas

Puede organizar elementos en listas ordenadas y desordenadas.

### 4.1. Listas ordenadas

1. Primer artículo
2. Segundo punto
3. Tercer punto
    1. Elemento sangrado
    2. Elemento sangrado
        1. Elemento doble sangrado
4. Cuarto punto

### 4.2. Listas desordenadas

- Primer artículo
- Segundo punto
- Tercer punto
    - Elemento sangrado
    - Elemento sangrado
        - Elemento doble sangrado
- Cuarto punto

En vez de guiones (-), tambien se pueden usar * o +. Por ejemplo:

* Primer punto con asterisco.
+ Segundo punto con más

### 4.3 Lista de tareas

- [x] Redactar la nota de prensa
- [ ] Actualizar el sitio web
- [ ] Contactar con los medios


# 5. Cambios tipográficos

Para crear distintos tipos de tipografías se usan elementos como *, ~, etc. Ejemplo de estas estas tipográfias a continuacion.

**Me encanta el texto en negrita .**

# **Me encanta el texto en negrita y encabezado.**

***Me encanta el texto en negrita e itálico.***

~~**Me encanta el texto en negrita y tachado.**~~

*Me encanta el texto itálico.*

# *Me encanta el texto itálico y encabezado.*

~~Me encanta el texto tachado.~~

# ~~Me encanta el texto tachado y encabezado.~~

==Me encanta el texto remarcado.==

# ==Me encanta el texto remarcado y encabezado.==

# 6. Citas en bloque

> Dorothy la siguió a través de muchas de las hermosas habitaciones de su castillo.

### 6.1. Citas en bloque con varios párrafos

>Dorothy la siguió a través de muchas de las hermosas habitaciones de su castillo.
>
>La bruja le ordenó que limpiara las ollas y las teteras, que barriera el suelo y que mantuviera el fuego alimentado con leña.

### 6.2. Citas en bloque anidadas

>Dorothy la siguió a través de muchas de las hermosas habitaciones de su castillo.
>
>>La bruja le ordenó que limpiara las ollas y las teteras, que barriera el suelo y que mantuviera el fuego alimentado con leña.

### 6.3. Citas en bloque con otros elementos

> ## ¡Los resultados trimestrales lucen geniales!
>
> - Los ingresos estaban por las nubes.
> - Las ganancias fueron mayores que nunca.
>
>*Todo* va según lo **previsto** .

# 7. Tablas

Esta es la forma de hacer una tabla en Markdown:

| Encabezado 1 | Encabezado 2 | Encabezado 3 |
| :--- | :---: | ---: |
| Celda Izquierda | Celda Centro | Celda Derecha |
| Datos Fila 1 | Datos Fila 2 | Datos Fila 3 |

Otra tabla de ejemplo:

| Producto | Precio | Stock |
| :--- | :---: | ---: |
| Manzana | $1.50 | 100 |
| Pera | $1.20 | 75 |
| Naranja | $0.90 | 120 |

# 8. Insertar Imágenes en Markdown


### 8.1 Imagen local
1. Entramos en la ruta de la imagen e insertamos la imagen

![Pungüino de Linux](/pingu.png)

### 8.2 Imagen externa

1. Hacemos lo mismo que en la imagen anterior, pero despues metemos la imagen en un enlace

[![Logo de Ubuntu](/Ubuntu.png)](https://upload.wikimedia.org/wikipedia/commons/thumb/9/9e/UbuntuCoF.svg/1200px-UbuntuCoF.svg.png)

# 9. Snippets de cógido

En el símbolo del sistema, escribe `nano`.

Borrar la pantalla de Windows en CMD se usa `cls`

```
System.out.println();
numero = s.nextInt();
```

# Emojis
 Para esto necesitaremos una extension llamada *Markdown Emoji*  para poder verlos

:smile:
:anguished:
:open_mouth:
:hushed:





