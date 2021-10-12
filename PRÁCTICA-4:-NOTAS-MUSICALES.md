# **Resumen**
En esta cuarta práctica de laboratorio se desarrolló un sistema basado en microcontrolador que nos permitía instrumentar una bocina o unos audífonos para posteriormente reproducir 3 diferentes melodías. De esta forma, continuamos con objetivos impuestos en la práctica 3 de dar uso de puertos, interrupciones y timers en sistemas donde nos enfocamos en el tiempo de respuesta.

Para la selección de las melodías se asignó un _push button_ a cada una, teniendo 3 en total, a los cuáles se les asignaría los únicos 3 pines de entrada. Al seleccionar la melodía, esta se reproduce por un medio, el cuál sería el _buzzer_, el único componente para el que se asignó un pin de salida.

Al momento de presionar determinado _push button_, dentro de la lógica impuesta por el programa, esta acción llamaría a una función que determinaría una secuencia escrita dentro de un arreglo de letras correspondientes a las notas a tocar. Para interpretar las letras correspondientes a las notas, se da uso de una función que, de acuerdo con la letra en turno, determinaría la frecuencia de la nota que se reproduce.

Una vez más, fue utilizado el software _MPLAB X IDE_ para programar este sistema escrito en lenguaje C. Posteriormente se comprobó el funcionamiento en el software de simulación _Proteus_ para finalmente implementarlo de manera física.


# **Conceptos básicos**
### _Lenguaje de programación C_
Lenguaje de medio nivel que dispone de las estructuras típicas de los lenguajes de alto nivel pero, a su vez, dispone de construcciones del lenguaje que permiten un control a bajo nivel. Con el se desarrollan tanto aplicaciones como sistemas operativos a la vez que forma la base de otros lenguajes más actuales como Java, C++ o C#. 

### _Transductores electroacústicos_
Es un dispositivo que transforma la energía eléctrica en acústica, o al revés. Estos son conocidos por todos en 2 tipos, micrófonos y altavoces. Un tipo de altavoz es un _buzzer_ (zumbador), el cuál al suministrar determinado voltaje produce un sonido a partir de un zumbido continuo o intermitente de un mismo tono.


# **Materiales**
 1) Protoboard: tablero con orificios conectados eléctricamente entre sí en el interior, sirve para el armado de circuitos debido a que se pueden conectar componentes eléctricos y cables.

 2) PIC18F4550: circuito integrado programable capaz de realizar y controlar tareas programadas. 8 Bits, 48 MHz, 32 KB, 2 KB, 40 pines.

 3) Resistencias de 10k ohms: componente eléctrico utilizado para reducir la cantidad de corriente que pasa a través de un conductor.

 4) Push button: componente eléctrico que realiza cierta función al presionarse, puesto que permite o evita el paso de corriente.

 5) Bocina: dispositivo capaz de transformar la energía eléctrica en energía acústica.

# **Descripción**
El propósito de esta práctica es reproducir canciones usando timers.
Se utilizaron 3 push buttons para seleccionar la canción que se quiere escuchar. Por este motivo, los pines RD1, RD2 y RD3 del PIC18F4550 se asignaron como entradas y sólo el pin RD0 como salida, pues por ahí se conectará la bocina o buzzer. Para delimitar los periodos de cada nota se utilizó Timer 0 del microcontrolador.

### _¿Cómo lo hace?_
Lo primero que se tiene que realizar es encender el Global Interrupt Enable, no es necesario hacer lo mismo con el Peripheral Interrupt Enable, pues el Timer 0 no es considerado como periférico. De la misma forma, se tiene que limpiar la Interrupt Flag del timer y encender su Enable individual.
```
INTCONbits.GIE = 1;
//INTCONbits.PEIE = 1;
INTCONbits.TMR0IF = 0;
INTCONbits.TMR0IE = 1;		
```
Se configura el Timer 0 para que siga al reloj interno, para que cuente las transiciones de BAJO a ALTO, con modo de 16 bits y que ignore el preescaler.
```
T0CONbits.T0CS = 0;
T0CONbits.T0SE = 0;
T0CONbits.T08BIT = 0;
T0CONbits.PSA = 1;
```
Dentro del ciclo infinito, lo único que se realiza es preguntar si cualquiera de los push buttons se ha pulsado. En cada caso, se llama a la función de la canción respectiva.
```
if(PORTDbits.RD1 == 1){
    firstSong();
}else if(PORTDbits.RD2 == 1){
    secondSong();
}else if(PORTDbits.RD3 == 1){
    thirdSong();
}
```
En la función de cada canción, se declara el arreglo que contiene los caracteres de las secuencia de notas. Las letras minúsculas denotan la nota normal y las mayúsculas los sostenidos. La letra `s` denota un silencio. Después hay una estructura `for`, con la cual se llama a una función que reproduce cada nota por un segundo.
```
void firstSong(){ // SUPER MARIO BROS
    // MI - MI - MI - DO - MI - SOL
    // DO - SOL- FA- LA- SI- LA#- LA- SOL- MI- SOL- LA- FA- SOL- MI- DO- RE- SI
    unsigned char notas[] = {'e','e','e','c','e','g','c','g','f','a','b','A','a','g','e','g','a','f','g','e','c','d','b'};
    for(int i=0; i<23; i++){
        parseNote(notas[i]); //tocar nota a la frecuencia determinada
    }
}
```
La función que reproduce las notas no hace más que identificar qué nota está indicada y asignar valores a dos variables: `df` es el entero que supone el doble de la frecuencia de la nota y `init` es el valor inicial con el que el timer debe empezar a contar hasta desbordarse en 65535, ya que el prescaler está desactivado. Después hay una estructura `if` que determina si la nota es un silencio; si no lo es, identifica el valor anterior de la salida, para ponerse al contrario. Acto seguido, se escribe el valor inicial del timer, se enciende el timer y se espera a que se desborde. Esto sucede por el doble de la frecuencia, ya que la frecuencia normal de la nota abarca un ciclo completo. Si es un silencio, se utilizan los valores iniciales de la letra DO, pero en ningún momento se pone en ALTO la salida, dejando que pase un segundo completo en BAJO.
```
void parseNote(unsigned char n){
    int df = 0;
    uint16_t init = 0;
    switch(n){
        case 'c': //261.63 Hz
            df = 523;
            init = 63624; // T = 3822 us -> T/2 = 1911 us
            break;
        case 'd': //293.67 Hz
            df = 587;
            init = 63832; // T = 3405 us -> T/2 = 1703 us
            break;
        ...
        case 's': //0 Hz
            df = 0;
            init = 0;
            break;
        default: // case 'c' -> 261.63 Hz
            df = 523;
            init = 63624; // T = 3822 us -> T/2 = 1911 us          
            break;
    }
    T0CONbits.TMR0ON = 0;
    INTCONbits.TMR0IF = 0;
    if(df == 0){
        PORTDbits.RD0 = 0;
        for(int i=0; i<=523; i++){
            TMR0_WriteTimer(63624);
            T0CONbits.TMR0ON = 1;
            while(INTCONbits.TMR0IF == 0);
            T0CONbits.TMR0ON = 0;
            INTCONbits.TMR0IF = 0;
        } 
    }else{
        for(int i=0; i<=df; i++){
            if(PORTDbits.RD0 == 0){
                PORTDbits.RD0 = 1;
            }else if(PORTDbits.RD0 == 1){
                PORTDbits.RD0 = 0;
            }
            TMR0_WriteTimer(init);
            T0CONbits.TMR0ON = 1;
            while(INTCONbits.TMR0IF == 0);
            T0CONbits.TMR0ON = 0;
            INTCONbits.TMR0IF = 0;
        } 
    }
}
```

# **Resultados**
El programa se editó en _MPLAB X IDE_ y se programó en lenguaje C. Sin embargo, se utilizó el software de simulación _Proteus 8 Professional_ para visualizarlo y comprobar su correcto funcionamiento antes de armarlo en físico. Esto gracias a que en _Proteus_ se puede simular el buzzer o bocina, ya que posee las librerías de este componente.

Para armar el circuito completo se utilizó el PIC18F4550, resistencias de 10K ohms, 3 push buttons y la representación de una fuente de voltaje de 5V para simular la señal en ALTO. También se puede añadir un osciloscopio para monitorear el comportamiento y frecuencias de las señales en contacto con el buzzer.

El esquemático del circuito se ve así:
![](https://github.com/dafsgit/Microcontrollers-P4/blob/main/images/circuito.png)

Una vez que se verificó que las frecuencias fueran las correctas para cada nota, el circuito se armó en físico, programando el PIC18F4550 con ayuda del Pickit 3 (o el programador universal que se encuentra en el laboratorio) y MPLAB X IPE.

El funcionamiento del circuito se puede ver al dar clic [AQUÍ](https://youtu.be/u4xxSOWGzTU). En la primera parte del vídeo, se puede apreciar cómo cambia la frecuencia de la señal dependiendo de la nota que esté sonando en ese momento. En la segunda parte se aprecia una de las canciones programadas; se amplificó un poco el audio, ya que el buzzer suena muy bajo. Encontramos que sin ponerle una resistencia en serie, el circuito no funciona. Sin embargo, si le colocamos una resistencia muy grande (10k ohms), el buzzer suena muy poquito. Para que se alcanzara a distinguir el cambio de nota, utilizamos una resistencia de 330 ohms.


# **Conclusiones**

Durante esta práctica presentamos muchas problemáticas para lograr que la bocina reproduciera los sonidos de las notas programadas: 
En el caso de la simulación en Proteus resolvimos el obstáculo al aumentar el valor de las resistencias de las bocinas. 
Por otro lado, para lograr la implementación física tuvimos aún más problemas, pues las configuraciones de los bits generadas en MPLAB no eran establecidas al cargar los archivos. Para solucionar esta falta de asignación, programamos los bits en el programador universal directamente.

