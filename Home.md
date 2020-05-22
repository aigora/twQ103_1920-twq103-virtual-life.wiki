![](https://github.com/aigora/twQ103_1920-twq103-virtual-life/blob/master/logo.png)

Virtual-Life es un juego de rol en el que el usuario comenzará siendo un bebé, y mediante la toma de decisiones irá progresando en su vida. El objetivo principal del juego es conseguir sobrevivir al mayor número de decisiones posibles, para así obtener una puntuación alta.

**1.-Descripción del juego:**

Al iniciar el juego el usuario se encontrará con un menú que tiene cuatro opciones.

![](https://github.com/aigora/twQ103_1920-twq103-virtual-life/blob/master/images/MenuPrincipal.png)

La primera opción es la de iniciar sesión para jugar, si el jugador escoge esta opción deberá contar con una cuenta creada con anterioridad. El programa le pedirá el nombre de usuario y la contraseña , en caso de que coincidan con uno ya existente comenzará el juego. Si no hay coincidencias, el programa repetirá la pregunta del nombre de usuario.

![](https://github.com/aigora/twQ103_1920-twq103-virtual-life/blob/master/images/Opcion_a_usuarioCorrecto.png)   ![](https://github.com/aigora/twQ103_1920-twq103-virtual-life/blob/master/images/Opcion_a_usuarioIncorrecto.png)

La segunda opción es la de registrarse. El usuario deberá crear una nueva cuenta introduciendo un nombre de usuario y una contraseña, si el nombre de usuario es coincidente con otro creado con anterioridad, el juego lo notificará para que sea modificado. Una vez creados un usuario y contraseña válidos comenzará el juego.

![](https://github.com/aigora/twQ103_1920-twq103-virtual-life/blob/master/images/Opcion_b_usuarioCorrecto.png)  ![](https://github.com/aigora/twQ103_1920-twq103-virtual-life/blob/master/images/Opcion_b_usuarioRepetido.png)

La tercera opción del menú es la opción instrucciones. Al elegirla el jugador podrá leer las instrucciones de juego y a su vez verá que se despliega otro submenú. Dos de las opciones de este submenú muestran al usuario más información sobre el juego, y la tercera sirve para regresar al menú principal.

![](https://github.com/aigora/twQ103_1920-twq103-virtual-life/blob/master/images/Opcion_c_Instrucciones.png)

La última de las opciones es salir, que como su nombre indica sirve para salir del juego y finalizar el programa.

Una vez comience el juego el usuario encontrará una serie de preguntas que deberá contestar para poder progresar con su vida virtual.

![](https://github.com/aigora/twQ103_1920-twq103-virtual-life/blob/master/images/PreguntaFormato.png)

Dependiendo de las respuestas dadas, el usuario irá sumando más o menos puntos de vida, que serán los que determinen si al llegar a una decisión importante podrá seguir jugando, o si entonces acaba su partida.
Cuando el usuario muera el juego se lo notificará y aparecerá el ránking con los usuarios que más puntos hayan conseguido.

![](https://github.com/aigora/twQ103_1920-twq103-virtual-life/blob/master/images/PreguntaImportante_sinOpcion.png)  ![](https://github.com/aigora/twQ103_1920-twq103-virtual-life/blob/master/images/PreguntaImportante_Ranking.png)

**2.-Funcionalidad:**

Para hacer este programa se han usado las librerías `stdio.h` para poder usar las funciones de entrada( `scanf()` y `fflush()`) y salida (`printf()`) ; y `string.h` para poder usar las funciones `strlen`,  `strcopy` y `strlen`.

Todo el menú y las preguntas del juego están englobadas en un bucle do-while cuya función es evitar que el programa tenga un error si el usuario se equivoca de opción e introduce una incorrecta por teclado.

La función menú es del tipo paso por referencia, imprime el menú y sus opciones y hace escoger una de ellas. Esa opción se guarda en la variable `char opcion` y al salir de la función el programa lee lo tecleado por el usuario
```
void Menu(char *opcion){
	system("cls");//Borrar pantalla	
	printf("VIRTUAL-LIFE\n Bienvenido al menu opciones:\n ");
	printf("Introduce la opcion:\n");
	printf("-----------------------\n");
	printf("a-Iniciar sesion para jugar\n");
	printf("b-Registrarse\n");
	printf("c-Intrucciones\n");
	printf("d-Salir\n");
	printf("-----------------------\n");
	fflush(stdin);
	scanf("%c",&*opcion);
```
El menú está programado con una instrucción switch-case con cuatro cases distintos. En el primero de ellos, el de iniciar sesión, se llama al fichero usuarios mediante la función `int CargarFichero(struct usuario datos[], int *nusuario)` que abre el fichero `usuarios.txt` previamente creado por el usuario (si es la primera vez) y carga todos los datos que hubiera en el fichero en un vector estructura struct usuario (nombre y contraseña). Esta función devuelve un 0 si no hay fichero y si lo encuentra un 1, por lo tanto el programa sigue. Si se ha encontrado el fichero el programa entrará a la función `void InicioSesion(char usuarioInicio[], int *nusuario,struct usuario datos[])`, que será la que pida los datos de usuario y contraseña al jugador. A continuación los compara con todos los cargados en el vector datos de forma que si coinciden con otros se permite el inicio de sesión, en caso de no haber coincidencias se repite la pregunta hasta que las haya.
```
case 'a': printf("INICIAR SESION\n");
					
	if(CargarFichero(datos,&nusuario)==0){
		return 0;
	}else{
		InicioSesion(usuarioInicio,&nusuario,datos);
	}	
	break;
```
En el segundo case, el de registro de usuario, se vuelve a usar la función cargarFichero para comprobar que exista el fichero usuarios.txt, en caso de que exista la función el programa entrará en la función CrearUsuario. Su utilidad es comparar el usuario introducido vía teclado con todos los usuarios cargados previamente en el vector estructuras datos. En el caso de haber dos usuarios iguales el programa lo notificará y le pedirá al jugador que cambie su nombre de usuario. Si no hay problemas, la función añade datos al vector (nuevo usuario y contraseña) y después guarda todo en el fichero. 
```
case 'b': printf("CREA UN USUARIO\nSigue las instrucciones\n");
					
	if(CargarFichero(datos,&nusuario)==0){
		return 0;
	}else{
		CrearUsuario(usuarioInicio,&nusuario,datos);
	}
	break;
```

El case ‘c’ llamará a la función Instrucciones que es de tipo void. Mediante un printf se mostrarán las instrucciones, a continuación con un bucle Do-While se entra en un submenú donde se puede elegir entre recibir más información o salir de este submenú, para conseguirlo se ha usado un condicional if else if dentro del bucle Do-While.
```
case 'c':printf("INSTRUCCIONES:\n");
			
	Instrucciones(&info);
			
	break;
```

Finalmente, el case ‘d’ imprimirá “Vuelve pronto” y acabará la ejecución del programa.
```
case 'd':printf("Vuelve pronto\n");
	break;
```
Si el usuario ha introducido la opción 'a' o la opción 'b', un condicional del tipo if, hará que se entre al conjunto de preguntas.

Cada pregunta está englobada en un do-while particular, para así evitar las mismas problemáticas que con el menú. Asimismo cada pregunta pedirá que el usuario introduzca una opción a b o c que se guardará en la variable `char decision`. Cada respuesta tiene asignados unos puntos de vida, guardados en la variable `int puntosVida`.

La instrucción condicional if else será la encargada de distribuir los puntos de vida en función de la opción elegida.

```
if(decision=='a'){
	puntosVida+=10;
}else if(decision=='b'){
	puntosVida+=5;
}else if(decision=='c'){
	puntosVida+=1;
}else{
	printf("Has introducido mal la opcion. Solo vale a,b o c\n");
}
```
Después de cada pregunta se ha introducido un `system("PAUSE")` para que al usuario le dé tiempo de leer el mensaje mostrado por pantalla.

A diferencia de las decisiones normales, en las decisiones importantes, si el costo de puntos de vida es superior al total de puntos del usuario, este muere. En ese caso los puntos de vida serán asignados a los puntos de muerte y se iniciará un condicional if con el que mediante la función `int CargarRanking(struct final resultados[], int *nfinal)`que abre el fichero `ranking.txt` y carga los datos que hubiera en el fichero en un vector estructuras `struct final resultados[]`.
```
if(CargarRanking(resultados,&nfinal)==0){
		return 0;
}else{
		Ranking(usuarioInicio,&puntosMuerte,&nfinal,resultados);
					
		//Ordenar el vector
		
```
En el caso de que este fichero exista y se haya abierto correctamente, un bucle for ordenará los datos del vector estructuras de mayor a menor.
```
for(i=0;i<nfinal-1;i++){
	for(j=i+1;j<nfinal;j++){
		if(resultados[i].puntosMuerte <resultados[j].puntosMuerte){
		aux=resultados[i];
		resultados[i]=resultados[j];
		resultados[j]=aux;
		}
	}
}
```
A continuación se iniciará la función `bannerRanking`  que imprime el banner del ranking por pantalla y se iniciará un bucle for que imprime los cinco mejores usuarios y sus puntos de muerte
```
bannerRanking();
for(i=0;i<5;i++){
     printf("%s %d\n",resultados[i].nombreUsuario,resultados[i].puntosMuerte);
}		
```

**3.-Diagrama de flujo**
![](https://github.com/aigora/twQ103_1920-twq103-virtual-life/blob/master/images/diagrama%20de%20flujo.png)
