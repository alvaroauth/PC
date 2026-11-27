## Primera Fecha 03/05/2023 ATIC

> 1. Resolver con **SEMÁFOROS** el siguiente problema. Para un experimento se tiene una red con _**15 controladores de temperatura**_ y dos _**módulos centrales**_. Los controladores cada cierto tiempo toman la temperatura mediante la función _medir()_ y la envía para que alguna de las centrales le indique que debe hacer (número de 1 a 10), y luego realiza esa acción mediante la función _actuar()_. Las centrales atienden los pedidos de los controladores de acuerdo al orden de llegada, usando la función _determinar()_ para determinar la acción que deberá hacer ese controlador (número de 1 a 10). **Nota:** el tiempo que espera cada controlador para tomar nuevamente la temperatura empieza a contar después de haber ejecutado la función _actuar()_.

> 2. Resolver con **MONITORES** el siguiente problema. Hay una boletería virtual que vende en forma online E entradas para un partido de fútbol a P personas (P > E) de acuerdo con el orden de llegada. Cuando la boletería atiende a una persona, si aún quedan entradas disponibles le envía el número de entrada vendida, sino le indica que no hay más entradas. **Nota:** suponga que existe la función _vender()_ que simula la venta de la entrada.

> 3. Resolver con **MONITORES** la siguiente situación. En un camino turístico hay un puente por donde puede pasar un vehículo a la vez. Hay _**N autos**_ que deben pasar por él de acuerdo con el orden de llegada. **Nota:** sólo se pueden usar los procesos _**Autos**_ (y los monitores que sean necesarios); suponga que existe la función _pasar()_ que simula el paso del auto por el puente.

1)
```
Cola c;
sem cant = 0;
sem mutexC = 1;
int accion[15];
sem listo[15] = ([15] 0);

Process Modulo[id:0..1]{
	int a; text m; int idC;
	while (true){
		P(cant);
		P(mutexC);
		pop(c, idC, m);
		V(mutexC);
		a = determinar(m);
		accion[idC] = a;
		V(listo[idC]);
	}
}

Process Controlador[id:0..14]{
	text m; int a;
	while(true){
		delay(T);
		m = medir();
		P(mutexC);
		push(c, id, m);
		V(mutexC);
		V(cant);
		P(listo[id]);
		a = accion[id];
		actuar(a);
	}
}
```

2)
```
Monitor Boleteria{
	cond espera;
	cond hayGente;
	int numero[P];
	Cola c;
	
	procedure llegar(id: in int; num: out int){
		push(c, id);
		signal(hayGente);
		wait(espera);
		num = numero[id];
	}
	
	procedure siguiente(id: out int){
		if (esperando == 0) wait(hayGente);
		pop(c, id);
	}
	
	procedure resolver(id: in int; num: in int){
		numero[id] = num;
		signal(espera);
	}

Process Persona[id:0..P-1]{
	int num;
	Boleteria.llegar(id, num);
}

Process Bole{
	int entradas = E;
	int id;
	for i := 1 to P do{
		Boleteria.siguiente(id);
		if (entradas == 0) Boleteria.resolver(id, -1);
		else {
			Boleteria.resolver(id, entradas);
			vender();
			entradas--;
		}
	}
}
```