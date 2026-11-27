<!---

This file is used to generate your project datasheet. Please fill in the information below and delete any unused
sections.

You can also include images in this folder and reference them in the markdown. Each image must be less than
512 kb in size, and the combined size of all images must be less than 1 MB.
-->

## How it works

This project is a combinational decoder . It takes a 4 - bit binary number
( inputs i1 to i4 , where i4 is the most significant bit ) and drives the
seven segments ( outputs o1 to o7 ) of a common - cathode 7 - segment display .
It shows the hexadecimal digits from 0 to F . There is no clock or memory :
each input combination always produces the same output 

## How to test

Set the inputs
\ newpage
\ section { Conclusiones }
\ subsection { Para la parte de \ LaTeX :}
\ subsubsection { Qu es \ LaTeX y para que sirve ?}
Latex , es un sistema que ayuda al usuario a preparar un documento . Con l puedes preparar cualquier tipo
de documento para presentarlo tanto en papel como en pantalla tales como manuscritos , cartas ,
a r t c u l o s de revistas y tesis .\\ \\
Existen procesadores de textos tales como Microsoft Word , la diferencia es la calidad profesional de los
documentos que produce Latex . La calidad de imprenta de Latex pueden ser usados en areas como
q u m i c a , f s i c a , c o m p u t a c i n , b i o l o g a , leyes , literatura , m s i c a y en cualquier otro tema el
c u l usen s i m b o l o g a s .\\ \\
Otra c a t a c t e r s t i c a es que te permite separar el contenido y el formato del documento . A s tener la
oportunidad de concentrarte en generar y escribir ideas en una parte y plasmar esas ideas en otra .\\
\\\ cite { IEEEreferencias : Ref3 }.
\ subsubsection { Qu alternativas a parte de Overleaf existen para producir documentos en \ LaTeX ?}
\ begin { itemize }
\ item MiKTeX
\ item Texmaker
\ item TeXstudio
\ item LyX
\ end { itemize }
\ subsection { Para la parte de c o n v o l u c i n :}
\ subsubsection { Qu es la c o n v o l u c i n de dos s e a l e s ?}
La o p e r a c i n de c o n v o l u c i n entre dos s e a l e s \ textbf { $f ( t ) $ } y \ textbf { $x ( t ) $ } genera una nueva s e a l
\ textbf { $g ( t ) $ } , la o p e r a c i n se define como :
\ begin { equation *}
g ( t ) = f ( t ) * x ( t ) = \ int_ { -\ infty }^{\ infty } f (\ tau ) x (t -\ tau ) d \ tau \ hspace {3 cm }
\ cite { IEEEreferencias : Ref2 }.
\ end { equation *}
\ subsubsection { Menciona algunas de las aplicaciones que tiene en T e l e m t i c a }
La c o n v o l u c i n y las operaciones relacionadas se encuentran en muchas aplicaciones en ciencias ,
i n g e n i e r a y m a t e m t i c a s . En el caso de t e l e m t i c a , las aplicaciones son las siguientes :
\ begin { itemize }
\ item Procesamiento de imagenes \\
El procesamiento de i m g e n e s en el dominio espacial es un rea de estudio visualmente rica que se
ocupa de las t c n i c a s de m a n i p u l a c i n de p x e l e s . Se realizan diferentes operaciones sobre las
i m g e n e s , que se tratan simplemente como matrices bidimensionales .
\ item Procesamiento de audio \\
Los auditorios , salas de cine y otras construcciones similares dependen en gran medida del concepto de
r e v e r b e r a c i n porque mejora la calidad del sonido en gran medida .\\\\
El proceso en el que la r e v e r b e r a c i n se simula digitalmente se denomina t c n i c a m e n t e " r e v e r b e r a c i n
de c o n v o l u c i n ". Con la r e v e r b e r a c i n de c o n v o l u c i n , puede convolucionar la respuesta de
impulso conocida de un rea con la de un sonido deseado para simular el efecto de r e v e r b e r a c i n
de un rea en particular .
\ item Inteligencia artificial \\
Las redes neuronales son un rea de inteligencia artificial que d i s e a circuitos imitando conexiones
en un cerebro humano . La i n t e r c o n e x i n entre las neuronas dentro del cerebro se modela como la
i n t e r c o n e x i n entre los nodos de m l t i p l e s capas que constituyen una
red \ cite { IEEEreferencias : Ref1 }.
\ end { itemize }
\ subsubsection { Cules son las ventajas de hacer c o n v o l u c i n de dos s e a l e s causales , de longitud
infinita y que tengan una sola e x p r e s i n ?}
La ventaja de generar s e a l e s causales por medio de la c o n v o l u c i n es que la s e a l resultante es mas
factible su r e a l i z a c i n y su c o m p r e n s i n para aquel que la va a leer .
\ newpage
\ section { Apendice }
Codigos que se ocuparon para graficar las formulas 5 , 11 , 12 y 14.
Los codigos tambien se pueden checar en la siguiente liga :\\
\ href { https :// octave - online . net / bucket ~ H Nc kt j iD zp R 6C xY w KY z8 D z }{ Codigos de graficas 5 , 11 , 12 , y 14} \\
\ subsection { Codigos formula 5}

## External hardware

List external hardware used in your project (e.g. PMOD, LED display, etc), if any
