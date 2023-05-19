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
Para buscar los datos, pedimos que parámetro se quiere buscar entre un intervalo, para ello, hemos creado una función para cada parámetro compara el parámetro introducido con el del vector de estructuras recorriéndolo con un bucle por cada intervalo. Por ejemplo, el del pH:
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


