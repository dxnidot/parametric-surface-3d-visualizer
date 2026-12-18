# Guía de uso en clase

Guía breve para operar **VectorCalc 3D** con el grupo. Funciona en cualquier navegador moderno; no requiere instalar nada.

## 1. Cómo leer la pantalla

| Zona | Qué hay |
|---|---|
| **Izquierda (visor 3D)** | La superficie, los ejes y los vectores. Abajo, la leyenda de colores y la barra de cámara. |
| **Derecha (panel)** | Pestaña **Funciones y Animación** (se captura la función y se mueve el punto) y pestaña **Desarrollo Analítico** (derivadas y producto cruz paso a paso). |

**Colores de los vectores** (iguales en el visor, en la leyenda y en el panel):

| Color | Vector |
|---|---|
| Ámbar | Posición **r**(u,v) |
| Rosa | Tangente **rᵤ** (se mueve u, v fija) |
| Cian | Tangente **rᵥ** (se mueve v, u fija) |
| Verde | Normal **n = rᵤ × rᵥ** |

**Ejes:** X en rojo, Y en verde y Z en azul, cada uno con su letra en el extremo positivo. Z es el eje vertical.

**Escala:** la gráfica se ajusta sola para caber en pantalla. La leyenda indica `Escala: 1 cuadro = k u`, es decir, cuántas unidades reales vale un cuadro de la cuadrícula. Los números de las etiquetas flotantes son siempre las coordenadas **reales**, no las de pantalla.

## 2. Clase en 5 pasos (para el profesor)

1. **Elegir superficie.** En *1. Elige o crea tu superficie* hay seis ejemplos. "Hoja del Profesor" es el punto de partida; "Silla de Montar" y "Enneper" son buenas para comparar formas.
2. **Fijar un punto.** En *3. Punto (u₀, v₀)* escribe valores exactos o mueve los deslizadores. El punto blanco **P** se mueve sobre la superficie.
3. **Mostrar los vectores.** Verifica que estén marcadas las casillas de r, tangentes, normal y plano tangente. Pregunta al grupo: *¿por qué la normal sale perpendicular al plano?*
4. **Ir al desarrollo.** En la pestaña **Desarrollo Analítico** se ven rᵤ, rᵥ, el determinante y las componentes de n, para que los alumnos lo comparen con su cuaderno.
5. **Animar.** Elige una trayectoria y pulsa **Reproducir**. El punto avanza desde donde estaba y los vectores y etiquetas se actualizan en vivo.

## 3. Controles

**Cámara**

- **Arrastrar** con el ratón: gira. **Rueda**: acerca o aleja. **Clic derecho + arrastrar**: desplaza.
- Botones **3D Iso**, **XY**, **XZ**, **YZ**: vistas estándar (isométrica, superior, frontal, lateral). *3D Iso* restablece la vista.
- **Giro Cámara**: activa o desactiva el giro automático.

**Superficie propia**

- Escribe x(u,v), y(u,v), z(u,v) y pulsa **Actualizar Gráfica**. Se aceptan `+ - * / ^`, `sin`, `cos`, `sqrt`, `pi`, etc. (por ejemplo, `sin(u)*cos(v)`).
- Ajusta el **dominio** de u y v. Para superficies trigonométricas usa de `0` a `6.28`.
- Si hay un error en la expresión, aparece un mensaje en rojo debajo de los campos.

**Animación**

| Trayectoria | Qué hace |
|---|---|
| Circular (u y v) | Recorre una circunferencia en el plano (u,v). |
| Solo variar u | Recorre la curva coordenada v = v₀. |
| Solo variar v | Recorre la curva coordenada u = u₀. |
| Recorrido completo 2D | Barre todo el dominio. |

El deslizador de velocidad ajusta la rapidez. Si pausas, el punto se queda donde está.

**Otros**

- La casilla **Etiquetas 3D** activa o desactiva las coordenadas flotantes y las letras X, Y, Z.
- El deslizador **Escala visual de vectores** cambia su tamaño si se ven muy grandes o muy pequeños.
- **Código GeoGebra / Python** genera comandos para copiar y pegar la misma superficie en GeoGebra 3D o en Matplotlib.
- **Modo Reel** oculta el panel derecho para proyectar o grabar en pantalla completa.

## 4. Ejemplo rápido para alumnos: el toro

Pega estos valores en los campos de la función:

| Campo | Valor |
|---|---|
| x(u,v) | `(2 + cos(v)) * cos(u)` |
| y(u,v) | `(2 + cos(v)) * sin(u)` |
| z(u,v) | `sin(v)` |
| Dominio u y v | de `0` a `6.28` |

Prueba qué pasa con la normal al dar la vuelta por dentro y por fuera del toro.

## 5. Consejos para proyectar

- Usa **Modo Reel** y una vista isométrica; las etiquetas se leen mejor con pocos vectores a la vez.
- Si el salón está iluminado, sube el brillo del proyector: el fondo es oscuro a propósito.
- En pantallas táctiles los botones y deslizadores tienen un tamaño mayor.
- Con poca luz o sin proyector, activa solo r y la normal para reducir el ruido visual.

## 6. Problemas frecuentes

| Síntoma | Qué revisar |
|---|---|
| Solo se ve un pedazo de la superficie | El dominio es pequeño; amplíalo (para ángulos, `0` a `6.28`). |
| Mensaje rojo al actualizar | Revisa paréntesis y que uses `u` y `v` como variables, con `*` para multiplicar. |
| Los vectores no se ven | Verifica las casillas de visibilidad y la escala visual de vectores. |
| Las fórmulas aparecen como `$...$` | Falló la carga de KaTeX por falta de conexión; recarga con internet. |
| Se ve muy pequeña la gráfica | Es la escala automática; consulta cuántas unidades vale un cuadro en la leyenda. |
