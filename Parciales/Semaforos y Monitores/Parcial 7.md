## Tercera Fecha 9-12-24

> 1. Existe una sala de cine 3D, a las que asisten N personas a ver una película. Antes de entrar a la salsa, los asistentes deben retirar los anteojos 3D en la máquina repartidora que se encuentra en la entrada. Se debe simular el uso de la máquina repartidora de anteojos 3D, con capacidad para A anteojos (A < N). Además, existen un repositor encargado de reponer los anteojos en la máquina cuando se agotan. Los usuarios usan la máquina según el orden de llegada. Cuando les toca usarla, sacan un par de anteojos y luego se dirigen a la sala. En caso de que la máquina se quede sin anteojos, entonces le debe avisar al repositor para que cargue nuevamente la máquina en forma completa. Luego de la recarga, saca un par de anteojos y se retira. Implemente un programa que permita resolver el problema anterior usando **SEMÁFOROS**. **Nota:** maximizar la concurrencia; la reposición de anteojos no debe impedir que otros asistentes puedan agregarse a la fila.

> 2. En el Registro de la Propiedad se pueden realizar 4 trámites administrativos diferentes. Para cada trámite, hay un puesto de atención específico. Existen 100 personas que se dirigen a la oficina para resolver un trámite particular. La persona deja su trámite en el puesto correspondiente y espera a que le entreguen el resultado. El puesto atiende a las personas que le corresponden de acuerdo con el orden de llegada. Implemente un programa que permita resolver el problema anterior usando **MONITORES**. **Notas:** maximizar la concurrencia; todos los procesos deben terminar; la función _obtenerPuesto()_ retorna el número de puesto al que la persona debe dirigirse para su trámite; la función _obtenerTrámite()_ retorna el trámite a realizar; la función _procesarTrámite(t)_ procesa el trámite recibido como entrada y retorna su resultado.

1)
```
Cola c;
bool libre = true;
sem mutexLibre = 1;
sem turno[N] = ([N] 0);
Anteojo ant[A];    // Vector cargado
int ult = 0;
sem repuse = 0;
sem faltan = 0;

Process Persona[id:0..N-1]{
	Anteojo a; int sig;
	P(mutexLibre);
	if (libre == true){
		libre = false;
		V(mutexLibre);
	} else {
		push(c, id);
		V(mutexLibre);
		P(turno[id]);
	}
	
	if (ult == A){
		V(faltan);
		P(repuse);
	}
	
	a = ant[ult];
	ult++;
	
	P(mutexLibre);
	if (empty(c)) libre = true;
	else{
		pop(c, sig);
		V(turno[sig]);
	}
	V(mutexLibre);
}

Process Repositor{
	while(true){
		P(faltan);
		recargarAnteojos(ant);
		ult = 0;
		V(repuse);
	}
}
```

```
Monitor Contador{
	int cant = 0;
	
	procedure seguir(ok: out bool){
		cant++;
		ok = (cant < 100);
	}
}

Monitor Oficina[ident:0..3]{
	Cola c;
	cond espera;
	cond hayGente;
	text respuesta[N];
	int atendidos = 0;
	bool terminar = false;
	
	procedure llegar(id: in int; tramite: in text; res: out text){
		push(c, id, tramite);
		signal(hayGente);
		wait(espera);
		res = respuesta[id];
	}
	
	procedure atenderTramite(id: out int; t: out text; ok: out bool){
		while (empty(c) and not terminar) wait(hayGente);
		if (!terminar) pop(c, id, t);
		ok = not terminar;
	}
	
	procedure resolverTramite(id: in int; res: in text; avisar: out bool){
		respuesta[id] = res;
		signal(espera);
		atendidos++;
		if (atendidos == 100) avisar = true;
		else avisar = false;
	}
	
	procedure fin(){
		termianr = true;
		signal(hayGente);
	}
}

Process Persona[id:0..99]{
	int idC; text t; text res;
	[idT, t] = obtenerTramite();   // ID y tramite
	Oficina[idT].llegar(id, t, res);
}

Process Puesto[id:0..3]{
	int idC; text t; bool ok; text res; bool avisar; bool sigo;
	Oficina[id].atenderTramite(idC, t, ok)
	while (ok){
		res = procesatTramite(t);
		Oficina[id].resolverTramite(idC, res, sigo);
		Contador.seguir(sigo);
		if (!sigo) for i := 0 to 3 do Oficina[i].fin();
		Oficina[id].atenderTramite(idC, t, ok)
	}
}
```

