# Programación Concurrente ATIC y Redictado – Primera Fecha – 14/05/2025

> 1. Resolver con SEMÁFOROS el siguiente problema. En un laboratorio de genética trabajan 20 empleados que deben usar un pirosecuenciador de a uno a la vez, de acuerdo con el orden de llegada.
> 
> Nota: sólo se pueden usar los procesos que representen a los empleados; cada empleado usa sólo una vez el pirosecuenciador; suponga que existe la función `USAR()` que simula el uso de este instrumento por parte del empleado.

> 2. Resolver con SEMÁFOROS el siguiente problema. Se tiene un vector A de 1.000.000 de números, del cual se debe obtener la suma de todos los valores utilizando 5 procesos Worker. Al terminar todos los procesos deben imprimir el resultado final.
>
> Nota: maximizar concurrencia; únicamente se pueden usar los 5 procesos Worker.

> 3. Resolver con MONITORES el siguiente problema. En una oficina hay un supervisor, un empleado y 50 personas que solicitan por mail una operación. El empleado sólo atiende CONSULTAS, mientras que el supervisor sólo atiende TRÁMITES; cada uno atiende sus pedidos de acuerdo con el orden de llegada. Cada persona envía UNA solicitud que puede ser para un TRÁMITE o para una CONSULTA, y luego espera a que le envíen el resultado.
> 
> Nota: maximizar concurrencia; la persona sabe de qué tipo es la consulta; el empleado y el supervisor NO deben terminar su ejecución.


1)
```
Cola c;
sem mutex = 1;
bool libre = true;
sem turno[20] = ([20] 0);

Process Empleado[id:0..19]::
	int sig;
	P(mutex);
	if (libre){
		libre = false;
		V(mutex);
	} else {
		push(c, id);
		V(mutex);
		P(turno[id]);
	}
	
	USAR();
	
	P(mutex);
	if (empty(c)){
		libre = true;
	} else {
		pop(c, sig);
		V(turno[sig]);
	}
	V(mutex);
```

2)
```
int cant = 1000000;
int A[cant];
int divisiones = cant DIV 5;
int total = 0;
sem semtot = 1;
sem imprimir = 0;
int terminaron = 0;

Process Worker[id:0..4]::
	int suma = 0;
	int ini = id * divisiones;
	int fin = ini + divisiones - 1;
	for i := ini to fin do
		suma += A[i];
	
	P(semtot);
	terminaron++;
	total += suma;
	if (terminaron == 5){
		for i := 0 to 4 do
			V(imprimir);
	}
	V(semtot);
	P(imprimir);
	Informar(total);
```

3)
