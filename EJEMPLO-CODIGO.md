```c
 void searchReg(int sd){ // Función que busca en dataDogs.dat las mascotas con el mismo nombre
   char petName[NAME_SIZE];
   printf("\tIngrese el nombre de la mascota, este no debe superar los 32 caracteres, si lo hace solo se guardaran los primeros 32: "); // Recibe el nombre del registro a buscar
   getchar();
   fgets(petName, NAME_SIZE, stdin);
   petName[strlen(petName)-1]=0;
   checkSend(sd, petName, NAME_SIZE, 0, "petName"); // Envía al servidor el nombre del registro a buscar
   int exists = 0;
   checkRecv(sd, &exists, sizeof(int), MSG_WAITALL, "exists"); // Recibe del servidor si el registro existe o no en dataDogs

   if(!exists){
     printf("\t%s\n", "Este registro no existe");
     exeMenu(sd);
     return;
   }

```