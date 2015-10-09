# Bienvenido a la Wiki de VisualMath!

## Objetos de la librería VisualMath.

### VM.V3

Entrada: Tripla (x,y,z) o Dupla (x,y)
Salida: Un vector *(x,y,z)* en el espacio R3 o un vector *(x,y)* en el espacio R2.
Valor predeterminado: (0,0,0)

#### Ejemplo

```
    var v_x= new VM.V3(4,6);
```

#### Atributos

    * .x : Primera componente del vector.
    * .y : Segundaa componente del vector.
    * .z : Tercera componente del vector.

#### Características

Hereda todas las características de [Vector3](http://threejs.org/docs/#Reference/Math/Vector322).

### VM.V3String

Entrada: Un vector *(x,y,z)*
Salida: Una cadena con las coordenadas de un vector *(x,y,z)* en R3.

#### Ejemplo

```
"A : " + VM.V3String(gl.vector.v3[0]) + " + <br>
B : " +VM.V3String(gl.vector.v3[1])  + " <br>
= C : "  + VM.V3String(gl.vector.v3[2]) ;
```

#### Atributos


#### Características



### VM.keyboard

Identifica y maneja el estado actual de teclado. 

#### Ejemplo

```
VM.Keycontrols (v3 , vstep)    
```

#### Atributos
#### Características

### VM.keyControls 

Entrada: Un vector *(x,y,z)*, un número real vstep.
Salida: Transforma el vector *(x,y,z)* la magnitud de vstep en la dirección de la tecla : 
    *Teclas **a d**: Cambian la componente *x*.
    *Teclas **w s**: Cambian la componente *y*.
    *Teclas **q e**: Cambian la componente *z*.

#### Ejemplo

```

``` 

#### Atributos
#### Características


### VM.Axis

Entrada: Vector con las marcas deseadas en el eje, opciones con las siguientes parametrizaciones posibles
    *textSize: Tamaño del texto.
    *textHeight: Profundidad del texto.
    *font: Fuente, la cual debe ser cargada con anterioridad.
    *lineColor: Color de las líneas que hacen las marcas.
    *textColor: Color del texto.
Salida: Dibuja un eje con las marcas deseadas y las opciones deseadas.

#### Ejemplo

```
    ticks = [-10,-5,-2,0,2,5,10]
    axis = new VM.Axis(ticks);
    scene.add(axis)
``` 

#### Atributos

    * .lookAt : Cuando la cámara cambia de posición, usar esta función para que el texto de las marcas estén de frente a la cámara.
    * .textTranslate : En el caso de que el texto no se alinee con el eje correctamente, usar esta función para acomodar el texto en el espacio R3.

#### Características

### VM.Vector

Entrada: Coordenadas de destino, origen y opciones que parametrizan el vector: 
    * vectorColor: Le aplica el color al vector.
Salida: Gráfica del vector con el destino, el origen y las opciones deseadas.

#### Ejemplo

```

``` 

#### Atributos
#### Características



#### Ejemplo

```

``` 

#### Atributos
#### Características



#### Ejemplo

```

``` 

#### Atributos
#### Características







