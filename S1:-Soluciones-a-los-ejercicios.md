![](https://github.com/myTeachingURJC/2023-2024-LTAW/raw/main/Soluciones/Portada/Portada.png)

# Soluciones. S1: Lenguajes de marcado. Markdown

## Contenido

* [Ejercicio 1](#ejercicio-1)  
* [Ejercicio 2](#ejercicio-2)  
* [Ejercicio 3](#ejercicio-3)  
* [Ejercicio 4](#ejercicio-4)  
* [Ejercicio 5](#ejercicio-5)  
* [Autores](#autores)
* [Licencia](#licencia)
* [Enlaces](#enlaces)


## Ejercicio 1

* **a)** La primera línea es una **etiqueta especial** que indica el **tipo de documento**. La definición de este documento se encuentra en el fichero local **urjc_ml.dtd**. El programa que haga el procesado de este documento deberá abrir primero el documento de la definición para saber **qué etiquetas son válidas** y poder así validar el documento o encontrar **errores en su sintáxis**

* **b)** Al no incluirse esa línea, el analizador sintáctico no sabrá de qué tipo de documento se trata, y por tanto no podrá analizarlo. Se producirá un error

* **c)** En el documento DTD están definidas las etiquetas de nuestro lenguaje (Su gramática). Sin saber su contendio no tenemos ni idea de si las etiquetas usadas son válidas o no. Por ello NO PODEMOS DETERMINAR si es válido o no. (Por ejemplo, la etiqueta <nombre> podría ser que no estuviese definida, o que la etiqueta para definir un nomobre fuese <name>. No lo sabemos). Sin embargo, sí podemos ver que es sintáticamente correcto (o bien formado), ya que todas las etiquetas siguen la sintáxis de SGML. Resumiendo: Sí es un documento sintacticamente correcto, pero no podemos determinar si es válido o no.

* **d)** La tercera línea es un comentario que ha puesto el creador del archivo. POr tantao, NO HACE NADA. Es información para el creador

* **e)** En total hay 9 etiquetas de apertura. Si las ponemos en orden sería: \<urjc_ml\>, \<campus\>, \<nombre\>, \<escuela\>, \<nombre\>, \<grado\>, \<nombre\>, \<asignatura\> y \<asignatura\>. Y de cierra hay otras 9. Las mismas pero con el símbolo / delante del nombre de la etiqueta. La Primera etiqueta es especial: Es autocontenida. Lo mismo con la etiqueta del comentario

* **f)** Diagrama de contenedores:

![](https://github.com/myTeachingURJC/2023-2024-LTAW/raw/main/Soluciones/S01/Ej1-01.png)

* **g)** Estructura en árbol del documento:

![](https://github.com/myTeachingURJC/2023-2024-LTAW/raw/main/Soluciones/S01/Ej1-02.png)

## Ejercicio 2

* **a)** Documento SGML que representa la estructura dada:

```sgml
<!DOCTYPE Universidad SYSTEM "Universidad.dtd">

<Universidad>
  <Escuela>
    <Nombre>ETSI Telecomunicacion</Nombre>
    <Grado>
      <Nombre>Ingeniería en Sistemas Audiovisuales y Multimedia</Nombre>
      <Asignatura>LTAW</Asignatura>
      <Asignatura>CSAAI</Asignatura>
      <Asignatura>ASA II</Asignatura>
    </Grado>
      <Nombre>Ingeniería en Robótica Software</Nombre>
      <Asignatura>AC</Asignatura>
    <Grado>
    </Grardo>
  </Escuela>
</Universidad>
```

* **b)** ¿Cuántos elementos contenedores hay? Indica sus nombres

Los elementos contenedores son aquellos que tiene en su interior otros elementos. En total hay **11 Elementos contenedores**. Si los contamos por niveles, tenemos lo siguiente: En el nivel 0 está *Universidad*. En el nivel 1: *Escuela*. En el nivel 2: *Nombre*, *Grado*, y *Grado*. En el nivel 3: *Nombre*, *Asignatura*, *Asignatura*, *Asignatura*, *Nombre*, *Asignatura*

* **c)** ¿Cuantos elementos terminales hay?**

Los elementos terminales son los que no contienen otros elementos, y están situados justo al final de cada rama. En total hay 7. Si los contamos por niveles tenemos: En el nivel 3: "ETSI Telecomunicación". En el nivel 4: "Ingeniería en Sistemas Audiovisuales y Multimedia", "LTAW", "CSAAI", "ASA II", "Ingeniería en Robótica Software", "AC"

* **d)** En el nivel 3 hay en total 7 elementos. Si los escribimos de izquierda a derecha son: "ETSI Telecomunicacion", "Nombre", "Asignatura", "Asignatura", "Asignatura", "Nombre", "Asignatura"

## Ejercicio 3

**a)** Escribe el documento en SGML que representa esa estructura

```sgml
<!DOCTYPE Generic SYSTEM "generic.dtd">

<Generic>
  <Contenedor>
    Texto 5
    <Contendor>
      <Contenedor>
        <Contenedor>
          Texto 1
        </Contenedor>
        Texto 2
      </Contenedor>
      Texto 3
      <Contenedor>
        Texto 4
      </Contenedor>
    </Contenedor>
  </Contenedor>
</Generic>
```
* **b)** Cuantos elementos hay en total?

En total hay 11 elementos

* **c)** ¿Cuantos elementos terminales hay?. Indica sus valores

  Hay 5 elementos terminales. Nivel 2: "Texto 5". Nivel 3: "Texto 3". Nivel 4: "Texto 2" y "Texto 4". Nivel 5: "Texto 1"

* **d)** ¿Cuantos elementos no terminales hay?. Indica cuántos hay en cada nivel

Hay 6 elementos no terminales. Nivel 0: hay 1 (Generic). Nivel 1: 1 (Contendor). Nivel 2: 1 (Contenedor). Nivel 3: 2. Nivel 4: 1

* **e)** ¿Cuantos elementos hay en el nivel 5?.Indica sus nombres

En el Nivel 5 sólo está el elemento terminal "Texto 1"

## Ejercicio 4

* **a)** Dibuja Su **diagrama de contenedores**

![](https://github.com/myTeachingURJC/2023-2024-LTAW/raw/main/Soluciones/S01/Ej4-01.png)

* **b)** Dibuja su **estructura en árbol**

![](https://github.com/myTeachingURJC/2023-2024-LTAW/raw/main/Soluciones/S01/Ej4-02.png)

### Ejercicio 5

Está resuelto en la propia Sesión 1, como ejemplo de uso del Markdown

# Autores

* [Juan González-Gómez](https://github.com/Obijuan) (Obijuan)

![](https://raw.githubusercontent.com/myTeachingURJC/2019-20-LAB-AO/master/wiki/Portada/logos-urjc-gsyc-peloto.png)

# Licencia

![](https://github.com/Obijuan/digital-electronics-with-open-FPGAs-tutorial/raw/master/wiki/portada/attribution-share-alike-creative-commons-license.png)

# Enlaces

* [Universidad Rey Juan Carlos de Madrid](https://www.urjc.es/)
* [Escuela Técnica Superior de Ingeniería de Telecomunicaciones (URJC)](https://www.urjc.es/universidad/facultades/escuela-tecnica-superior-de-ingenieria-de-las-telecomunicaciones/content/etsit-escuela-tecnica-superior-de-ingenieria-de-telecomunicacion)