Con el fichero dado de fuentes de Lavapies, hemos abierto el fichero en modo lectura, y lo hemos guardado en el int main como vector de estructuras, siendo el tamaño una variable declarada como TAM_FUENTE.
```
	char nconductividad[20], nturbidez[20], ncoliformes[20], npH[20], nparametro[20];
	fentrada = fopen("202301_Lavapies.txt", "r");
	if (fentrada == NULL) {
		printf("Error, no puede abrir el fichero.\n");
		return 0;
	}
	fscanf(fentrada, "%s %s %s %s %s",  nparametro, npH, nconductividad, nturbidez, ncoliformes);
	i=0;
	fuentes=0;
	 while(fscanf(fentrada, "%s %f %d %d %d", barrio[i].fuente, &barrio[i].pH, &barrio[i].conductividad, &barrio[i].turbidez, &barrio[i].coliformes)!= EOF){
	 	i++;
		fuentes=i;	
	}

	fclose(fentrada);
```

Nada más abrir el programa, nos encontramos con una ventana de inicio de sesión. En el que si ya eres un usuario registrado, inicias sesión como profesor, si eres un usuario que no está incluido en el fichero, entras como alumno. Mediante un fichero creado por nosotros, hemos asociado un nombre de usuario y una contraseña si se quiere entrar al programa iniciando sesión.

```
raquelcedazo	1nf0rmat1c4
fuensantapiedra	asintotas85
javieralbeniz	electroncillo8
javiersanguino	basecanonica04
elenacerro	conveccionnt6
ricardoledesma	ferritaledeburita
pilarsaavedra	fenolesyalcoholes
marreciovista   caballera
irenemartin	itsthefinal
rosabarajas	efectomesomero
```
   

Te pedirá tu usuario, si has introducido uno ya existente, el programa te dirá que eres un profesor y , a continuación , te pedirá la contraseña asociada a tu usuario hasta que ambas se introduzcan correctamente. En este apartado del programa, como profesor se dispondrá de un menú principal en el que se puede realizar la opción que desee el usuario.

Si abres el programa como alumno, solo se dispondrá la opción de obtener información adicional sobre las fuentes.
<img width="272" alt="inicio" src="https://github.com/aigora/twQ103_2223-aquadata/assets/101015469/0c0bd2d5-e059-4177-8ba9-a368574daaef">

 Dentro de la primera opción.
Se podrán buscar datos de fuentes determinadas o estadísticas de las mismas, 
Para buscar los datos, pedimos qué parámetro se quiere buscar entre un intervalo determinado, para ello, hemos creado una función para cada parámetro en el que se compara el parámetro introducido con el del vector de estructuras recorriéndolo con un bucle por cada intervalo. Por ejemplo, el del pH:
```

void buscarph(struct Tfuente barrio[], float ph, int TAM_FUENTE){
                        int i=0;

                        if(ph>=6 && ph<=6.5){
                            printf("Las fuentes con un ph mas cercanas a %f que se encuentran entre 6 y 6.5 son:\n", ph);
                            for(i=0;i<TAM_FUENTE;i++){
                              if (barrio[i].pH >=6 && barrio[i].pH<=6.5)
                                printf("%s %f %d %d %d\n", barrio[i].fuente, barrio[i].pH, barrio[i].conductividad, barrio[i].turbidez, barrio[i].coliformes);}}
                        else if(ph<=7){
                            printf("Las fuentes con un ph mas cercanas a %f que se encuentran entre 6.5 y 7 son:\n", ph);
                          	for(i=0;i<=TAM_FUENTE;i++){
                                    if (barrio[i].pH >=6.5 && barrio[i].pH<=7)
                                        printf("%s %f %d %d %d\n", barrio[i].fuente, barrio[i].pH, barrio[i].conductividad, barrio[i].turbidez, barrio[i].coliformes);}}

                        else if(ph<=7.5){
                            printf("Las fuentes con un ph mas cercanas a %f que se encuentran entre 7 y 7.5 son:\n", ph);
                        	for(i=0;i<TAM_FUENTE;i++){
							  if (barrio[i].pH >=7 && barrio[i].pH<=7.5)
                                printf("%s %f %d %d %d\n", barrio[i].fuente, barrio[i].pH, barrio[i].conductividad, barrio[i].turbidez, barrio[i].coliformes);}}

                         else if(ph<=8){
                            printf("Las fuentes con un ph mas cercanas a %f que se encuentran entre 7.5 y 8 son:\n", ph);
                        for(i=0;i<TAM_FUENTE;i++){
							  if (barrio[i].pH >=7.5 && barrio[i].pH<=8)
                                printf("%s %f %d %d %d\n", barrio[i].fuente, barrio[i].pH, barrio[i].conductividad, barrio[i].turbidez, barrio[i].coliformes);}}}

```
Si se elige la opción de estadística, se podrán conocer las medias de cada parámetro de las fuentes totales. Para ello realizado una función `media´ por cada parámetro que se pide. Por ejemplo el de conductividad:
```
float mediac (struct Tfuente barrio[], int dim) {
	int i=0;
	float media=0;

for(i=1;i<=dim;i++){
		media += barrio[i].conductividad;}


	return (media);
}
```
También, se podrán conocer, la mejor fuente de todas y la peor, con un ranking a base de puntos, hemos caracterizado "la mejor fuente", como una que tenga un pH entre 6.8 y 7.2, una conductividad mayor que 190, una turbidez y coliformes nula. La que tenga más puntos se imprime como la "mejor fuente" y la que tenga menos puntos se imprime como la "peor fuente"
```
	for(i=1;i<TAM_FUENTE;i++){
                    if(barrio[i].pH >= 6.8 && barrio[i].pH <= 7.2){
                       barrio[i].puntos1=3;
                    } else if(barrio[i].pH > 7.2 && barrio[i].pH <= 8){
                        barrio[i].puntos1 = 2;
                    }else if(barrio[i].pH >=6 && barrio[i].pH < 6.8){
                        barrio[i].puntos1 = 1;
                    }else {
                        barrio[i].puntos1= 0;}
                    if(barrio[i].conductividad >= 190){
                        barrio[i].puntos2= 3;
                    } else if (barrio[i].conductividad >= 145){
                         barrio[i].puntos2= 2;
                    } else if (barrio[i].conductividad >= 100){
                         barrio[i].puntos2= 1;
                    }else {
                         barrio[i].puntos2= 0;
                    }
                    if(barrio[i].turbidez == 0){
                        barrio[i].puntos3= 3;
                    }else if (barrio[i].turbidez >= 1 && barrio[i].turbidez <= 4){
                        barrio[i].puntos3= 1;
                    }else {
                        barrio[i].puntos3= 0;}
                    if(barrio[i].coliformes == 0){
                         barrio[i].puntos3= 3;
                    }else {
                         barrio[i].puntos3= 0;}
                         barrio[i].ptotal = barrio[i].puntos1 + barrio[i].puntos2 + barrio[i].puntos3;
                        }

                    mejorfuente = barrio[0];
                       for(i=1; i< TAM_FUENTE; i++){
                        if (mejorfuente.ptotal  < barrio[i].ptotal){
                            mejorfuente=barrio[i];
                            }
                        }

                    printf("La mejor fuente es la %s.\n", mejorfuente.fuente);

                    peorfuente = barrio[0];
                       for(i=1; i< TAM_FUENTE; i++){
                        if (peorfuente.ptotal  > barrio[i].ptotal){
                            peorfuente=barrio[i];
                            }
                        }

                    printf("La peor fuente es la %s.\n", peorfuente.fuente);
```


Por último, se imprimirán por pantalla las distintas de media de cada parámetro.`
```


            	printf("Media conductividad: %f\n", mediac (barrio, TAM_FUENTE)/TAM_FUENTE);
            	printf("Media PH %f\n", mediaspH (barrio, TAM_FUENTE)/TAM_FUENTE);
				printf("Media turbidez: %f\n", mediasturbidez (barrio, TAM_FUENTE)/TAM_FUENTE);
				printf("Media coliformes: %f\n", mediascoliformes (barrio, TAM_FUENTE)/TAM_FUENTE);
            	break;
           }
		   }while ( opciondato != 'B' && opciondato != 'E');
		break;

```

En próximo lugar, si se ha entrado como opción profesor, la opción permitirá al usuario ingresar una o varias fuentes al programa con sus datos correspondientes. Para ello, se ha contado con el número previo de fuentes más la añadida o añadidas y mediante un bucle for se pedirán los datos nuevos. 
Más tarde, se abrirá el fichero que contiene los datos de las fuentes previas, en modo escritura.
En último lugar, gracias a la función fprintf, los datos nuevos quedarán escritos en el fichero original, quedando entonces añadidos y se cerrará el fichero mediante fopen.



```
	case 2:

			printf("Introduce el n%cmero de fuentes que quieres a%cadir\n", 163, 164);
			scanf("%d", &fnuevas);
			TAM_NUEVO = TAM_FUENTE + fnuevas;

			for(i=TAM_FUENTE; i<TAM_NUEVO; i++){
				printf("Introduce el ph de la fuente %d: ", i+1);
				scanf("%f", &barrio[i].pH);
				printf("Introduce la conductividad de la fuente %d: ", i+1);
				scanf("%d", &barrio[i].conductividad);
				printf("Introduce la turbidez de la fuente %d: ", i+1);
				scanf("%d", &barrio[i].turbidez);
				printf("Introduce el n%cmero de colonias coliformes de la fuente %d: ",163, i+1);
				scanf("%d",  &barrio[i].coliformes);
			}
			TAM_FUENTE = TAM_NUEVO;
        printf("A%cadida al sistema de fuentes\n", 164);

		fsalida=fopen("202301_Lavapies.txt", "w"); //modo escritura
		if(fsalida==NULL){
		printf("Error, no puede crear el fichero.\n");
		return 0;
	}
	//PASO 2:Escribir el archivo
        fprintf(fsalida, "%s %s %s %s %s\n",  nparametro, npH, nconductividad, nturbidez, ncoliformes);
        for(i=0; i<TAM_FUENTE; i++){
				fprintf(fsalida,"Fuente_%d %f %d %d %d\n", i+1, barrio[i].pH, barrio[i].conductividad, barrio[i].turbidez, barrio[i].coliformes);

			}
	//PASO3: Cerrar el archivo
	fclose(fsalida);


			break;
```
La tercera opción que el usuario podrá escoger es el apartado de información. Se ha creado una nueva variable llamada nepecies la cual, dependiendo del tipo de coliformes que contenga una determinada fuente, se imprimirán por pantalla, diferentes datos. 
Para ellos, mediante un bucle for, se ha recorrido el parámetro "Coliformes" de cada fuente del fichero. El usuario podrá conocer las causas y advertencias sobre las fuentes que tengan un o dos tipos de coliformes patógenos, además de los benefecios de las fuentes que no los tengan. Tras introducir el número de coliformes deseados entre 0 y 2, se imprimirán aquellas fuentes que porten el número de coliformes introducido. En el caso de que el usuario introduzca un valor superior a 2 u otro elemento, se le notificará que no hay esa cantidad de coliformes.



```
  printf("%cHola usuario%c", 173,33);
				printf("En este apartado podr%cs conocer informaci%cn sobre el peligro de la presencia de los coliformes y sus 
                                consecuencias\n", 160,162);

				printf("Para empezar, los coliformes son un grupo de bacterias utilizadas como indicadores de contaminaci%cn fecal en el 
                                agua.\n", 162);

				printf("En una fuente local, se pueden encontrar diferentes tipos de coliformes, pero los m%cs comunes son Escherichia 
                                coli y Enterococcus faecalis.\n", 160);

				printf("Estos microorganismos pueden ser peligrosos para la salud si se consumen en grandes cantidades, ya que pueden 
                                causar enfermedades como gastroenteritis, diarrea y fiebre tifoidea.\n");

				printf("Por lo tanto, es importante que el agua de la fuente local se analice regularmente para detectar la presencia de 
                                estos y otros contaminantes y tomar medidas adecuadas para garantizar su seguridad.\n");

				printf("\n");
				printf("Ahora que conoces un poco m%cs sobre estas especies, %c te gustar%ca saber un poco m%cs sobre las especies 
                                espec%cficas de cada fuente?\n", 160,168,161, 160, 161);

				printf("%cDe qu%c fuentes quieres advertirte, sobre las fuentes que tienen 0 , 1 o 2 colonias%c\n", 168, 130, 63);
				scanf("%d", &nespecies);

				if(nespecies == 0){
            		        printf("Las fuentes que tienen %d especies son:\n", nespecies);
            		        for(i=0;i<TAM_FUENTE;i++){

            		 	if (barrio[i].coliformes == 0)
            				printf("%s\t%f\t%d\t%d\t%d\n", barrio[i].fuente, barrio[i].pH, barrio[i].conductividad, barrio[i].turbidez, 
                                        barrio[i].coliformes);}
            		                printf("No hay ninguna especie coliforme en estas fuentes.\n");

            		                printf("Por lo tanto, los beneficios de no tener coliformes en las fuentes son m%cltiples, como una reducci%cn en 
                                        el riesgo de enfermedades transmitidas por el agua,\n", 163, 162);

					printf("Una mejora en la calidad del agua para uso recreativo y agr%ccola, y una mayor confianza en la seguridad 
                                        del suministro de agua potable.\n", 161);

					printf("Adem%cs, la eliminaci%cn de los coliformes puede reducir los costos asociados con el tratamiento y la 
                                        purificaci%cn del agua.\n", 160, 162,162);}
                   	else if(nespecies == 1){
					for(i=0;i<TAM_FUENTE;i++){
            			if (barrio[i].coliformes == 1)
            				printf("%s %f %d %d %d\n", barrio[i].fuente, barrio[i].pH, barrio[i].conductividad, barrio[i].turbidez, 
                                        barrio[i].coliformes);}
           			 printf("En estas fuentes se encuentra una sola especie, la Escherichia coli, una bacteria que se localiza com%cnmente en 
                                 el tracto intestinal de los seres humanos y animales.\n", 163);

	 printf("Si esta bacteria se encuentra en grandes cantidades en una fuente, puede indicar la presencia de contaminaci%cn fecal y, por lo tanto, 
         de otros pat%cgenos peligrosos para la salud.\n", 162,162);

					printf("\n");

					printf("La exposici%cn a la Escherichia coli puede provocar enfermedades como gastroenteritis, diarrea, fiebre y 
                                        en casos extremos, insuficiencia renal y anemia hemol%ctica.\n", 162, 161);

					printf("Es importante tomar medidas adecuadas para garantizar la seguridad del agua de la fuente y evitar la 
                                         exposici%cn a estos riesgos potenciales para la salud.\n", 162);}
           		 else if(nespecies == 2){
            		for(i=1;i<TAM_FUENTE;i++){
            			if (barrio[i].coliformes == 2)
            				printf("%s %f %d %d %d\n", barrio[i].fuente, barrio[i].pH, barrio[i].conductividad, barrio[i].turbidez, barrio[i].coliformes);}

            		printf("En estas fuentes, se observan 2 diferentes colonias\n");

            		printf("Encontrar la  Escherichia Coli y la  Enterococcus faecalis puede ser muy nocivo para la salud, ya que se combinan las 
                        causas perjudiciales de ambos pat%cgenos.\n", 162);

					printf("Beber agua con altos niveles de Enterococcus faecalis puede causar enfermedades gastrointestinales, 
                                        infecciones del tracto urinario, sepsis y endocarditis.\n");

					printf("Algunas cepas de Enterococcus faecalis pueden ser resistentes a los antibi%cticos, lo que hace que las 
                                        infecciones sean dif%cciles de tratar.\n", 162, 161);

					printf("Adem%cs, la exposici%Cn a la Escherichia coli puede provocar enfermedades como gastroenteritis, diarrea, 
                                        fiebre, insuficiencia renal y anemia hemol%ctica.\n", 160, 162, 161);

					printf("Es importante tomar medidas adecuadas para garantizar la seguridad del agua potable en estas fuentes y 
                                        evitar la exposici%cn a estos riesgos potenciales para la salud.\n", 162);}

            else{

			 	printf("No hay esa cantidad de colonias coliformes \n");}
			break;

```
La última parte tiene que ver con las funciones creadas para calcular las diferentes medias. Debido a que el programa que no permite crear una función general que calcule las distintas medias de cada parámetro. Se tuvieron que crear cada una de manera individual. 
Además, si el usuario podrá seleccionar un parámetro entre: coliformes, pH, turbidez y conductividad; Y una vez seleccionado, ingresar un número determinado y mediante distintos rangos creados, se imprimiran las fuentes que estén acorde al número introcido.
```




}}while(opcionprofesor > 4 || opcionprofesor < 1);//corchete del primer switch case y del primer do
	if(opcionprofesor == 4){
		return 0;}
}}//corchetes del int main y del else

void buscarph(struct Tfuente barrio[], float ph, int TAM_FUENTE){
                        int i=0;

                        if(ph>=6 && ph<=6.5){
                            printf("Las fuentes con un ph m%cs cercanas a %f que se encuentran entre 6 y 6.5 son:\n", 160, ph);
                            for(i=0;i<TAM_FUENTE;i++){
                              if (barrio[i].pH >=6 && barrio[i].pH<=6.5)
                                printf("%s %f %d %d %d\n", barrio[i].fuente, barrio[i].pH, barrio[i].conductividad, barrio[i].turbidez, barrio[i].coliformes);}}
                        else if(ph<=7){
                            printf("Las fuentes con un ph m%cs cercanas a %f que se encuentran entre 6.5 y 7 son:\n", 160, ph);
                          	for(i=0;i<=TAM_FUENTE;i++){
                                    if (barrio[i].pH >=6.5 && barrio[i].pH<=7)
                                        printf("%s %f %d %d %d\n", barrio[i].fuente, barrio[i].pH, barrio[i].conductividad, barrio[i].turbidez, barrio[i].coliformes);}}

                        else if(ph<=7.5){
                            printf("Las fuentes con un ph m%cs cercanas a %f que se encuentran entre 7 y 7.5 son:\n", 160, ph);
                        	for(i=0;i<TAM_FUENTE;i++){
							  if (barrio[i].pH >=7 && barrio[i].pH<=7.5)
                                printf("%s %f %d %d %d\n", barrio[i].fuente, barrio[i].pH, barrio[i].conductividad, barrio[i].turbidez, barrio[i].coliformes);}}

                         else if(ph<=8){
                            printf("Las fuentes con un ph m%cs cercanas a %f que se encuentran entre 7.5 y 8 son:\n", 160, ph);
                        for(i=0;i<TAM_FUENTE;i++){
							  if (barrio[i].pH >=7.5 && barrio[i].pH<=8)
                                printf("%s %f %d %d %d\n", barrio[i].fuente, barrio[i].pH, barrio[i].conductividad, barrio[i].turbidez, barrio[i].coliformes);}}}


void buscarcond(struct Tfuente barrio[],int conductividad, int TAM_FUENTE){
	int i=0;

                        if(conductividad>=100 && conductividad<=150){
                            printf("Las conductividades m%cs cercanas de %d que se encuentran entre 100 y 150 son:\n",160, conductividad);
                          for(i=0;i<TAM_FUENTE;i++){

                              if (barrio[i].conductividad >=100 && barrio[i].conductividad<=150)
                                printf("%s %f %d %d %d\n", barrio[i].fuente, barrio[i].pH, barrio[i].conductividad, barrio[i].turbidez, barrio[i].coliformes);}}

                        else if(conductividad>150 && conductividad<=200){
                            printf("Las conductividades m%cs cercanas de %d que se encuentran entre 150 y 200 son\n", 160, conductividad);
                              for(i=0;i<TAM_FUENTE;i++){
							  if (barrio[i].conductividad >=150 && barrio[i].conductividad<=200)
                         printf("%s %f %d %d %d\n", barrio[i].fuente, barrio[i].pH, barrio[i].conductividad, barrio[i].turbidez, barrio[i].coliformes);}}

                         else if(conductividad>200 && conductividad<=250){
                            printf("Las conductividades m%cs cercanas de %d que se encuentran entre 200 y 250 son\n", 160, conductividad);
                          for(i=0;i<TAM_FUENTE;i++){
							  if (barrio[i].conductividad >=200 && barrio[i].conductividad<=250)
                                printf("%s %f %d %d %d\n", barrio[i].fuente, barrio[i].pH, barrio[i].conductividad, barrio[i].turbidez, barrio[i].coliformes);}}

                        else if(conductividad>250 && conductividad<=300){
                            printf("Las conductividades m%cs cercanas de %d que se encuentran entre 250 y 300 son\n", 160, conductividad);
                              for(i=0;i<TAM_FUENTE;i++){
							  if (barrio[i].conductividad >=250 && barrio[i].conductividad<=300)
                                printf("%s %f %d %d %d\n", barrio[i].fuente, barrio[i].pH, barrio[i].conductividad, barrio[i].turbidez, barrio[i].coliformes);}}


}

void buscarturb (struct Tfuente barrio[],int turbidez, int TAM_FUENTE){
                        int i=0;

                        if(turbidez == 0){
                            printf("Las fuentes de turbidez %d son:\n", turbidez);
                          for(i=0;i<TAM_FUENTE;i++){
							  if (barrio[i].conductividad == 0)
                                printf("%s %f %d %d %d\n", barrio[i].fuente, barrio[i].pH, barrio[i].conductividad, barrio[i].turbidez, barrio[i].coliformes);}}

                        else if(turbidez == 1){
                            printf("Las fuentes de turbidez %d son\n", turbidez);
                            for(i=0;i<TAM_FUENTE;i++){
							  if (barrio[i].conductividad == 1)
                                printf("%s %f %d %d %d\n", barrio[i].fuente, barrio[i].pH, barrio[i].conductividad, barrio[i].turbidez, barrio[i].coliformes);}}

                         else if(turbidez == 2){
                            printf("Las fuentes de turbidez %d son\n", turbidez);
                         for(i=0;i<TAM_FUENTE;i++){

                              if (barrio[i].conductividad == 2)
                                printf("%s %f %d %d %d\n", barrio[i].fuente, barrio[i].pH, barrio[i].conductividad, barrio[i].turbidez, barrio[i].coliformes);}}

                        else if(turbidez == 3){
                            printf("Las fuentes de turbidez %d son\n", turbidez);

                             for(i=0;i<TAM_FUENTE;i++){
							  if (barrio[i].conductividad == 3)
                                printf("%s %f %d %d %d\n", barrio[i].fuente, barrio[i].pH, barrio[i].conductividad, barrio[i].turbidez, barrio[i].coliformes);}}

                        else if(turbidez == 4){
                            printf("Las fuentes de turbidez %d son\n", turbidez);

                              if (barrio[i].conductividad == 4)
                                printf("%s %f %d %d %d\n", barrio[i].fuente, barrio[i].pH, barrio[i].conductividad, barrio[i].turbidez, barrio[i].coliformes);}

                            else if(turbidez == 5){
                            printf("Las fuentes de turbidez %d son \n", turbidez);
                           for(i=0;i<TAM_FUENTE;i++){
                              if (barrio[i].conductividad == 5)
                                printf("%s %f %d %d %d\n", barrio[i].fuente, barrio[i].pH, barrio[i].conductividad, barrio[i].turbidez, barrio[i].coliformes);}}

                            else if(turbidez == 10){
                            printf("Las fuentes de turbidez %d son\n", turbidez);
                           for(i=0;i<TAM_FUENTE;i++){
                              if (barrio[i].conductividad == 10)
                                printf("%s %f %d %d %d\n", barrio[i].fuente, barrio[i].pH, barrio[i].conductividad, barrio[i].turbidez, barrio[i].coliformes);}}

                            else {
                                printf("No existen fuentes con esa conductividad\n");
                            }
                        }






void buscarcoliforme(struct Tfuente barrio[], int coliformes, int TAM_FUENTE){
                        int i=0;


                        if(coliformes == 0){
                            printf("Las fuentes con una cantidad de %d de colonias coliformes \n", coliformes);
                          for(i=0;i<TAM_FUENTE;i++){
                              if (barrio[i].coliformes == 0)
                                printf("%s %f %d %d %d\n", barrio[i].fuente, barrio[i].pH, barrio[i].conductividad, barrio[i].turbidez, barrio[i].coliformes);}}
                        else if(coliformes == 1){
                            printf("Las fuentes con una cantidad de %d de colonias coliformes \n", coliformes);
                            for(i=0;i<TAM_FUENTE;i++){
                                    if (barrio[i].coliformes == 1)
                                        printf("%s %f %d %d %d\n", barrio[i].fuente, barrio[i].pH, barrio[i].conductividad, barrio[i].turbidez, barrio[i].coliformes);}}
                        else if(coliformes == 2){
                            printf("Las fuentes con una cantidad de %d de colonias coliformes \n", coliformes);
                           for(i=0;i<TAM_FUENTE;i++){
                                    if (barrio[i].coliformes == 2)
                                        printf("%s %f %d %d %d\n", barrio[i].fuente, barrio[i].pH, barrio[i].conductividad, barrio[i].turbidez, barrio[i].coliformes);}}
                        else printf("No hay esa cantidad de colonias coliformes \n");
}
float mediac (struct Tfuente barrio[], int dim) {
	int i=0;
	float media=0;

for(i=1;i<=dim;i++){
		media += barrio[i].conductividad;}


	return (media);
}
float mediaspH (struct Tfuente barrio[], int dim) {
	int i=0;
	float media=0;
for(i=1;i<=dim;i++){
		media += barrio[i].pH;}


	return (media);
}
float mediasturbidez(struct Tfuente barrio[], int dim) {
	int i=0;
	float media=0;

for(i=1;i<=dim;i++){
		media += barrio[i].turbidez;}


	return (media);
}
float mediascoliformes(struct Tfuente barrio[], int dim) {
	int i=0;
	float media=0;
	for(i=1;i<=dim;i++){

		media += barrio[i].coliformes;}


	return media;}