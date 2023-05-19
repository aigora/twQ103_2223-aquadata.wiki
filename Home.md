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
	TAM_FUENTE=0;
	 while(fscanf(fentrada, "%s %f %d %d %d", barrio[i].fuente, &barrio[i].pH, &barrio[i].conductividad, &barrio[i].turbidez, &barrio[i].coliformes)!= EOF){
		i++;
		TAM_FUENTE++;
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

```

	do{

	printf("Introduce la opción que desee\n");
	printf("1: Buscar Datos de la fuente\n");
	printf("2: Anadir otra fuente\n");
	printf("3: Información\n");
	printf("4: Salir del programa\n");
	scanf("%d", &opción);
```
 Dentro de la primera opción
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
Si se elige la opcion de éstaditica, se podrán conocer las medias de cada parámetro de las fuentes totales. Para ello realizado una función `media´ por cada parámetro que se pide. Por ejemplo el de conductividad:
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
