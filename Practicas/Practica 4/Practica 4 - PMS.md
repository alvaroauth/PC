**1. Suponga que existe un antivirus distribuido que se compone de R procesos robots Examinadores y 1 proceso Analizador. Los procesos Examinadores están buscando continuamente posibles sitios web infectados; cada vez que encuentran uno avisan la dirección, esperan la respuesta del Analizador, y luego continúan buscando. El proceso Analizador se encarga de hacer todas las pruebas necesarias con cada uno de los sitios encontrados por los robots para determinar si están o no infectados, para luego responderle al Examinador.**

**a) Analice el problema y defina qué procesos, recursos y comunicaciones serán necesarios/convenientes para resolverlo.**

**b) Implemente una solución con PMS donde el Analizador no considere el orden de los pedidos de los Examinadores.**

**c) Implemente una solución con PMS donde el Analizador sí considere el orden de los pedidos de los Examinadores.**

**d) Si los Examinadores no deben esperar la respuesta del Analizador, ¿cambiaría algo de la solución al inciso b)? ¿por qué?**

a) Examinador y robot
Analizador se comunica con el examinador que le mande mensajr y le devuelve la respuesta

b)
```
Process Examinador[id:0..R-1]{
	text infectado, res;
	while (true){
		infectado = buscarSitioInfectado();
		Analizador!pedido(id, infectado);
		Analizador?respuesta(res);
	}
}

Process Analizador {
	text infectado, res;
	int idE;
	while (true){
		Examinador[*]?pedido(idE, infectado);
		res = analizar(infectado);
		Examinador[idE]!respuesta(res);
	}
}
```

c)
```
Process Examinador[id:0..R-1]{
	text infectado, res;
	while (true){
		infectado = buscarSitioInfectado();
		Coordinador!pedido(id, infectado);
		Analizador?respuesta(res);
	}
}

Process Coordinador {
	Cola c;
	int idE; text infectado;
	while (true) {
		do Examinador[*]?pedido(idE, infectado) ->
			push(c, idE, infectado)
		[] not empty(c) ; Analizador?siguiente() ->
			pop(c, idE, infectado)
			Analizador!proximo(idE, infectado)
	}
}

Process Analizador {
	text infectado, res;
	int idE;
	while (true){
		Coordinador!siguiente();
		Coordinador?proximo(idE, infectado);
		res = Analizar(infectado);
		Examinador[idE]!respuesta(res);
	}
}
```

d) Habria que sacar la ultima sentencia que le manda la respuesta yel que la recibe ya que ambos son bloqueantes

---
**2. En un laboratorio de genética veterinaria hay 3 empleados. El primero de ellos continuamente prepara las muestras de ADN; cada vez que termina, se la envía al segundo empleado y vuelve a su trabajo. El segundo empleado toma cada muestra de ADN preparada, arma el set de análisis que se deben realizar con ella y espera el resultado para archivarlo. Por último, el tercer empleado se encarga de realizar el análisis y devolverle el resultado al segundo empleado.**

```
Process EmpleadoUno {
	text muestra;
	while (true) {
		muestra = prepararMuestra();
		Coordinador!mandoMuestra(muestra);
	}
}

Process Coordinador {
	Cola c; text m;
	
	do EmpleadoUno?mandoMuestra(m) ->
		push(c, m);
	[] not empty(c) ; EmpleadoDos?pedirMuestra() ->
		pop(c, m);
		EmpleadoDos!recibirMuestra(m);
	od
}

Process EmpleadoDos {
	text m, analisis, res;
	while (true) {
		Coordinador!pedirMuestra();
		Coordinador?recibirMuestra(m);
		analisis = analizar(m);
		EmpleadoTres!mandarAnalisis(analisis);
		EmpleadoTres?recibirResultado(res);
	}
}

Process EmpleadoTres {
	text a, res;
	while (true) {
		EmpleadoDos?mandarAnalisis(a);
		res = revisarAnalisis(a);
		EmpleadoDos!recibirResultado(res);
		archivar(res)
	}
}
```

---
**3. En un examen final hay N alumnos y P profesores. Cada alumno resuelve su examen, lo entrega y espera a que alguno de los profesores lo corrija y le indique la nota. Los profesores corrigen los exámenes respetando el orden en que los alumnos van entregando.

**a) Considerando que P=1.**

**b) Considerando que P>1.**

**c) Ídem b) pero considerando que los alumnos no comienzan a realizar su examen hasta que todos hayan llegado al aula.**

**Nota: maximizar la concurrencia; no generar demora innecesaria; todos los procesos deben terminar su ejecución**

a)
```
Process Alumno[id:0..N-1]{
	text examen, res;
	int nota;
	examen = obtenerExamen();
	res = resolver(examen);
	Coordinador!resoluciones(id, res);
	Profesor?notaObtenida(nota);
}

Process Coordinador {
	text res; int idA; int cant = 0;
	Cola c;
	do cant < N ; Alumno[*]?resoluciones(idA, res) ->
		push(c, idA, res);
		cant++;
	[] not empty(c) ; Profesor?aviso() ->
		pop(c, idA, res);
		Profesor!corregir(idA, res);
	od
}

Process Profesor {
	text res; int idA, nota;
	for i := 0 to N-1 {
		Coordinador!aviso();
		Coordinador?corregir(idA, res);
		nota = corregir(res);
		Alumno[idA]!notaObtenida(nota);
	}
}
```

b)
```
Process Alumno[id:0..N-1]{
	text examen, res;
	int nota, idP;
	examen = obtenerExamen();
	res = resolver(examen);
	Coordinador!resoluciones(id, res);
	Coordinador?quienCorrige(idP);
	Profesor[idP]?notaObtenida(nota);
}

Process Coordinador {
	text res; int idA; int cant = 0; int fin = 0;
	Cola c;
	do cant < N ; Alumno[*]?resoluciones(idA, res) ->
		push(c, idA, res);
		cant++;
	[] not empty(c) ; Profesor[*]?aviso(idP) ->
		pop(c, idA, res);
		Profesor[idP]!corregir(idA, res);
		Alumno[idA]!quienCorrige(idP);
	[] (cant == N) && (empty(c)) && (fin < P) ; Profesor[*]?aviso(idP) ->
		Profesor[idP]!corregir(-1, "FIN");
		fin++;
	od
}

Process Profesor[id:0..P-1] {
	text res; int idA, nota;
	Coordinador!aviso(id);
	Coordinador?corregir(idA, res);
	while (idA != -1) {
		nota = corregirExamen(res);
		Alumno[idA]!notaObtenida(nota);
		Coordinador!aviso(id);
		Coordinador?corregir(idA, res);
	}
}
```

---
**4. En una exposición aeronáutica hay un simulador de vuelo (que debe ser usado con exclusión mutua) y un empleado encargado de administrar su uso. Hay P personas que esperan a que el empleado las deje acceder al simulador de a una por vez, la usan por un rato y luego se retiran.**

**a) Implemente una solución donde el empleado sólo se ocupa de garantizar la exclusión mutua (sin importar el orden).**

**b) Modifique la solución anterior para que el empleado los deje acceder según el orden de su identificador (hasta que la persona i no lo haya usado, la persona i+1 debe esperar).**

**c) Modifique la solución a) para que el empleado considere el orden de llegada para dar acceso al simulador.**

**Nota: cada persona usa sólo una vez el simulador.**

a)
```
Process Persona[id:0..P-1]{
    Empleado!quieroUsar(id);
    usarSimulador();
    Empleado!termine();
}

Process Empleado {
    int id;
    for i := 0 to P-1 {
        Persona[*]?quieroUsar(id);
        Persona[id]?termine();
    }
}
```

b)
```
Process Persona[id:0..P-1]{
	Empleado?podesUsar();
	usarSimulador();
	Empleado!termine();
}

Process Empleado {
	int id;
	for i := 0 to P-1 {
		Persona[i]!podesUsar();
		Persona[i]?termine();
	}
}
```

c)
```
Process Persona[id:0..P-1]{
	Empleado!quieroUsar(id);
	Empleado?miTurno();
    usarSimulador();
    Empleado!termine();
}

Process Empleado {
	int cant = 0; int fin = 0;
	int id;
	bool libre = true;
	Cola c;
	do cant < P ; Persona[*]?quieroUsar(id) ->
		if (libre){
			libre = false;
			Persona[id]!miTurno();
		}
		else {
			push(c, id);
		}
		cant++;
	[] fin < P ; Persona[*]?termine() ->
		if (empty(c)){
			libre = true;
		}
		else {
			pop(c, id);
			Persona[id]!miTurno();
		}
		fin++;
	od
}
```

---
**5. En un estadio de fútbol hay una máquina expendedora de gaseosas que debe ser usada por E Espectadores de acuerdo con el orden de llegada. Cuando el espectador accede a la máquina en su turno, usa la máquina y luego se retira para dejar al siguiente. Nota: cada espectador usa la máquina sólo una vez.**

```
Process Espectador[id:0..E-1]{
	Maquina!quieroGaseosa(id);
	Maquina?miTurno();
	Maquina!termine()
}

Process Maquina {
	int cant = 0; int fin = 0;
	int id;
	Cola c; bool libre = true;
	do cant < E ; Espectador[*]?quieroGaseosa(id) ->
		if (libre){
			libre = false;
			Espectador[id]!miTurno();
		}
		else {
			push(c, id);
		}
		cant++;
	[] fin < E ; Espectador[*]?termine() ->
		if (empty(c)){
			libre = true;
		}
		else {
			pop(c, id);
			Espectador[id]!miTurno();
		}
		fin++;
	od
}
```