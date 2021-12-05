Welcome to the RRT-tictoc wiki!

<table>
<tr><th>Versión</th> <th>Aportación</th></tr>

<tr><td>TicTok 1</td>
<td><ul>
<li>Crear una topología con el lenguaje NED</li> 
<li>Crear módulos simples en C++</li>
<li>Fichero de configuración omnet.ini</li>
</ul></td>
</tr>

<tr><td>TicTok 2</td>
<td><ul>
<li>Añadir iconos a la topología NED</li> 
<li>Poner trazas en el código con EV</li>
</ul></td>
</tr>

<tr><td>TicTok 3</td>
<td><ul>
<li>Añadir variables de estado en los módulos</li> 
<li>Visualizar las variables en la simulación gráfica con WATCH</li>
</ul></td>
</tr>


<tr><td>TicTok 4</td>
<td><ul>
<li>Crear parámetros dinámicos con valor por defecto en NED</li> 
<li>Invocar su realización desde un módulo con par()</li>
<li>Inicializar parámetros en NED o en omnet.ini</li>
</ul></td>
</tr>


<tr><td>TicTok 5</td>
<td><ul>
<li>Herencia de módulos en NED</li> 
<li>Creación de submódulos en NED</li>
</ul></td>
</tr>

<tr><td>TicTok 6</td>
<td><ul>
<li>Envío de mensajes temporizados scheduleAt()</li> 
<li>Gestión de mensajes recibidos en handleMessage()</li>
</ul></td>
</tr>

<tr><td>TicTok 7</td>
<td><ul>
<li>Generación de números aleatorios y manejo de parámetros</li> 
<li>Expresiones paramétricas en C++ y omnet.ini</li>
</ul></td>
</tr>

<tr><td>TicTok 8</td>
<td><ul>
<li>Temporizaciones y cancelación de eventos -cancelEvent()-</li> 
<li>Creación de bubble() en simulación gráfica</li>
</ul></td>
</tr>


<tr><td>TicTok 9</td>
<td><ul>
<li>Envío de mensajes duplicados para simular la retransmisión. -dup()- </li> 
<li>Creación de funciones en los módulos</li>
</ul></td>
</tr>

<tr><td>TicTok 10</td>
<td><ul>
<li>Construir una topología en red con NED</li> 
<li>Crear un array de enlaces de entrada y de salida</li>
<li>Primer ejemplo de rutado aleatorio dentro de un módulo</li>
<li>Programación dinámica en NED</li>
</ul></td>
</tr>

<tr><td>TicTok 11</td>
<td><ul>
<li>Definición de tipos internos -types- en NED</li> 
<li>Creación de un tipo channel nuevo que hereda de un canal</li>
<li>Conexiones más simplificadas usando tipos</li>
</ul></td>
</tr>

<tr><td>TicTok 12</td>
<td><ul>
<li>Conexiones bidireccionales con inout en NED</li> 
<li>Obtener tamaño de los arrays de enlace con -gateSize()- </li>
</ul></td>
</tr>

<tr><td>TicTok 13</td>
<td><ul>
<li>Definición de clases derivadas de mensajes propias con los ficheros .msg</li> 
<li>Cast dinámico de objetos usando -check_and_cast<>()- </li>
<li>Uso de la ventana de inspección de OMNET++</li>
<li>Función -getIndex()- para identificar el orden de un módulo en un array</li>
</ul></td>
</tr>

<tr><td>TicTok 14</td>
<td><ul>
<li>Mostrar el número de mensajes enviados/recibidos</li> 
<li>Uso de -getDisplayString().setTagArg()- para mostrar datos en GUI</li>
<li>Primer ejemplo de rutado aleatorio dentro de un módulo</li>
</ul></td>
</tr>


<tr><td>TicTok 15</td>
<td><ul>
<li>Crear estadísticas con vectores de salida -cOutVector- e histogramas -cLongHistogram-</li> 
<li>Uso de -cOutVector.record()- para almacenar muestras de una variable en un vector</li>
<li>Uso de -cLongHistogram.collect()- para almacenar muestras en un histograma</li>
<li>Ficheros de salida de datos .sca .vec</li>
</ul></td>
</tr>

<tr><td>TicTok 16</td>
<td><ul>
<li>Recopilar datos estadísticos con señales -emit(signal,var)-</li> 
<li>Registrar una señal para realizar estadísticas -simsignal_t registerSignal()-</li>
<li>Definir las señales en NED -@signal[name](type="long")-</li>
<li>Definir las estadisticas a recoger en NED -@statistic[name](title="Descr"; source="varname"; record=vector,stats; interpolationmode=none)- </li>
<li>Activar y desactivar las estadísticas desde omnet.ini: +vector -histogram </li>
</ul></td>
</tr>

<tr><td>TicTok 17</td>
<td><ul>
<li>Añadir objetos (texto, gráficos o imágenes) en la simulación gráfica</li> 
<li>Crear objetos en el NED con @figure[]</li>
<li>Usar funciones de canvas para invocar a los objetos a representar</li>
</ul></td>
</tr>

<tr><td>TicTok 18</td>
<td><ul>
<li>Simulaciones con topologías dinámicas parametrizadas</li> 
<li>Programación dinámica de topología en NED con bucles for</li>
<li>Parámetros en omnet.ini para controlar las simulaciones</li>
</ul></td>
</tr>

</table>

