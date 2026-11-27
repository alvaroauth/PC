**1. Se dispone de un puente por el cual puede pasar un solo auto a la vez. Un auto pide permiso para pasar por el puente, cruza por el mismo y luego sigue su camino.**
```
Monitor Puente 
	cond cola; 
	int cant= 0; 
	Procedure entrarPuente () 
		while ( cant > 0) wait (cola); 
		cant = cant + 1; 
	end; 
	
	Procedure salirPuente () 
		cant = cant – 1; 
		signal(cola); 
	end; 
End Monitor; 

Process Auto [a:1..M] 
	Puente.entrarPuente(); 
	“el auto cruza el puente” 
	Puente.salirPuente(); 
End Process;
```
**a. ¿El código funciona correctamente? Justifique su respuesta. 
b. ¿Se podría simplificar el programa? ¿Sin monitor? ¿Menos procedimientos? ¿Sin variable condition? En caso afirmativo, rescriba el código. 
c. ¿La solución original respeta el orden de llegada de los vehículos? Si rescribió el código en el punto b), ¿esa solución respeta el orden de llegada?**

a) El codigo funciona correctamente, solo pasa un auto a la vez por el puente
b) Solo puede haber un auto en el puente a la vez, por lo que se podria poner el paso del puente dentro del monitor
```
Montior Puente
	procedure pasarPuente(){
		puente.cruzar();
	}
End Monitor;

Process Auto[id:0..N-1]::
	Puente.cruzar();
```
c) No se respeta ningun orden en niguna solucion

---
**2. Existen N procesos que deben leer información de una base de datos administrada por un motor que admite un número limitado de consultas simultáneas. a) Analice el problema y defina qué procesos, recursos y monitores/sincronizaciones serán necesarios/convenientes para resolverlo. b) Implemente el acceso a la base de datos por parte de los procesos, sabiendo que el motor de la base de datos puede atender a lo sumo 5 consultas de lectura simultáneas.**

```
Monitor BaseDeDatos
	cond cola;
	int libres = 5;
	
	procedure Pedir(){
		while (libres == 0) wait(cola);
		libres--;
	}
	procedure Liberar(){
		libres++;
		signal(cola);
	}
End Monitor

Process Proceso[id:0..N-1]::
	while (true) {
		BaseDeDatos.Pedir();
		bd.acceder();
		BaseDeDatos.Liberar();
	}
```

---
**3. Existen N personas que deben fotocopiar un documento. La fotocopiadora sólo puede ser usada por una persona a la vez. Analice el problema y defina qué procesos, recursos y monitores serán necesarios/convenientes, además de las posibles sincronizaciones requeridas para resolver el problema. Luego, resuelva considerando las siguientes situaciones: 
a) Implemente una solución suponiendo que no importa el orden de uso. Existe una función Fotocopiar() que simula el uso de la fotocopiadora. 
b) Modifique la solución de (a) para el caso en que se deba respetar el orden de llegada. 
c) Modifique la solución de (b) para el caso en que se deba dar prioridad de acuerdo con la edad de cada persona (cuando la fotocopiadora está libre, la debe usar la persona de mayor edad entre las que estén esperando para usarla). 
d) Modifique la solución de (a) para el caso en que se deba respetar estrictamente el orden dado por el identificador del proceso (la persona X no puede usar la fotocopiadora hasta que no haya terminado de usarla la persona X-1). 
e) Modifique la solución de (b) para el caso en que además haya un Empleado que le indica a cada persona cuándo debe usar la fotocopiadora. 
f) Modificar la solución (e) para el caso en que sean 10 fotocopiadoras. El empleado le indica a la persona qué fotocopiadora usar y cuándo hacerlo.**

a)
```
Monitor Fotocopiadora
	procedure usarFotocopiadora(){
		Fotocopiar()
	}
End Monitor

Process Persona[id:0..N-1]::
	Fotocpiadora.usarFotocopiadora();
```

b)
```
Monitor Fotocopiadora
	cond esperar[N];
	Cola c;
	bool libre = true;
	
	procedure entrar(id: in int){
		if (libre) libre = false;
		else{
			c.encolar(id);
			wait(esperar[id]);
		}
	}
	
	procedure salir(){
		int sig;
		if (c.empty()) libre = true;
		else{
			sig = c.desencolar();
			signal(esperar[sig]);
		}
	}
	
End Monitor

Process Persona[id:0..N-1]::
	Fotocopiadora.entrar(id);
	Fotocopiar();
	Fotocopiadora.salir();
```

c)
```
Monitor Fotocopiadora
	cond esperar[N];
	ColaEspecial c;
	bool libre = true;
	
	procedure entrar(id, edad: in int){
		if (libre) libre = false;
		else{
			c.encolar(id, edad);
			wait(esperar[id]);
		}
	}
	
	procedure salir(){
		int sig;
		if (c.empty()) libre = true;
		else{
			sig = c.desencolar();
			signal(esperar[sig]);
		}
	}
	
End Monitor

Process Persona[id:0..N-1]::
	int edad = ...
	Fotocopiadora.entrar(id, edad);
	Fotocopiar();
	Fotocopiadora.salir();
```

d)
```
Monitor Fotocopiadora
	cond esperar[N];
	bool libre[N] = ([N] false);
	
	procedure entrar(id: in int){
		if (!libre[id]) wait(esperar[id]); // se podria simplificar con int turno
	}
	
	procedure salir(id: in int){
		if (id != N-1){
			libre[id+1] = true;
			signal(esperar[id+1])
		}
	}
	
End Monitor

Process Persona[id:0..N-1]::
	Fotocopiadora.entrar(id);
	Fotocopiar();
	Fotocopiadora.salir(id);
```

e)
```
Monitor Fotocopiadora
	cond esperar[N];
	Cola c;
	cond hayGente;
	cond termine;
	
	procedure entrar(id: in int){
		c.encolar(id);
		signal(hayGente);
		wait(esperar[id]);
	}
	
	procedure salir(){
		signal(termine);
	}
	
	procedure siguiente(){
		int sig;
		if (c.empty()) wait(hayGente);
		sig = c.desencolar();
		signal(esperar[sig]);
		wait(termine);
	}
	
End Monitor

Process Persona[id:0..N-1]::
	Fotocopiadora.entrar(id);
	Fotocopiar();
	Fotocopiadora.salir();
	
Process Empleado:: 
	for i = 0 to N-1 
		Fotocopiadora.siguiente();
```

f)
```
Monitor Fotocopiadora
	cond esperar[N];
	Cola c;
	Cola impresoras = 0..9;
	int imp[N]
	cond hayGente;
	cond termine;
	
	procedure entrar(id: in int; impre: out int){
		c.encolar(id);
		signal(hayGente);
		wait(esperar[id]);
		impre = imp[id];
	}
	
	procedure salir(impre: in int){
		impresoras.encolar(impre);
		signal(termine);
	}
	
	procedure siguiente(){
		int sig; int i;
		if (c.empty()) wait(hayGente);
		sig = c.desencolar();
		if (impresoras.empty()) wait(termine);
		i = impresoras.desencolar();
		imp[id] = i; 
		signal(esperar[sig]);
	}
	
End Monitor

Process Persona[id:0..N-1]::
	int imp;
	Fotocopiadora.entrar(id, imp);
	Fotocopiar(imp);
	Fotocopiadora.salir(imp);
	
Process Empleado:: 
	for i = 0 to N-1 
		Fotocopiadora.siguiente();
```

---
**4. Existen N vehículos que deben pasar por un puente de acuerdo con el orden de llegada. Considere que el puente no soporta más de 50000 kg y que cada vehículo cuenta con su propio peso (ningún vehículo supera el peso soportado por el puente).**

```
Monitor Puente
	int pesoActual = 0;
	Cola c;
	cond esperar[N];
	
	procedure entrar(id, peso: in int){
		if ((!c.empty()) or (pesoActual + peso > 50000)){
			c.encolar(id, peso);
			wait(esperar[id]);
		} else {
			pesoActual += peso;
		}
	}
	
	procedure salir(peso: in int){
		pesoActual -= peso;
		if (!c.empty()){
			[id, pesoNuevo] = c.top();
			while (!c.empty()) and (pesoACtual + pesoNuevo <= 50000){
				c.pop();
				pesoActual += pesoNuevo;
				signal(esperar[id]);
				 if (!c.empty())[id, pesoNuevo] = c.top();
			}
		}
	}
End Monitor

Process Auto[id:0..N-1]::
	int peso = ...;
	Puente.entrar(id, peso);
	// pasar
	Puente.salir(peso)
```

---
**5. En un corralón de materiales se debe atender a N clientes de acuerdo con el orden de llegada. Cuando un cliente es llamado para ser atendido, entrega una lista con los productos que comprará, y espera a que alguno de los empleados le entregue el comprobante de la compra realizada. 
a) Resuelva considerando que el corralón tiene un único empleado. 
b) Resuelva considerando que el corralón tiene E empleados (E > 1). Los empleados no deben terminar su ejecución. 
c) Modifique la solución (b) considerando que los empleados deben terminar su ejecución cuando se hayan atendido todos los clientes.**

a)
```
Monitor Corralon
	int libre = true;
	Cola c;
	cond turno[N];
	cond lista;
	bool esperando = false;
	Lista l;
	Comprobante comp;
	
	procedure entrar(id: in int; lis: in Lista; co: out Comprobante){
		if (libre){
			libre = false;
		} else {
			c.encolar(id);
			wait(turno[id]);
		}
		l = lis;
		esperando = true;
		signal(lista)
		wait(comprobante);
		co = comp;
	}
	
	procedure salir(){
		int prox;
		if (c.empty()){
			libre = true;
		} else {
			prox = c.desencolar();
			signal(turno[prox]);
		}
	}
	
	procedure obtenerLista(lis: out Lista){
		if (not esperando) wait(lista);
		esperando = false;
		lis = l;
	}
	
	procedure entregar(c: in Comprobante){
		comp = c;
		signal(comprobante);
	}
End Monitor

Process Persona[id:0..N-1]::
	Lista l = ...;
	Comprobante c;
	Corralon.entrar(id, lista, c);
	Corralon.salir();
	
Process Empleado::
	Comprobante c;
	Lista l;
	while (true) {
		Corralon.obtenerLista(l);
		generarComprobante(c)
		Corralon.entregar(c);
	}
```

b)
```
Monitor Corralon
	int libres = E;
	Cola c;
	Cola emp;
	cond turno[N];
	cond lista[E];
	bool esperando[E] = ([E] false);
	Lista l[E];
	cond comprobante[E];
	Comprobante comp[E];
	
	procedure entrar(id: in int; lis: in Lista; co: out Comprobante){
		int idE;
		if (libres == 0){
			c.encolar(id);
			wait(turno[id]);
		} else { 
			libres--;
		}
		idE = emp.pop();
		l[idE] = lis;
		esperando[idE] = true;
		signal(lista[idE])
		wait(comprobante[idE]);
		co = comp[idE];
	}
	
	procedure obtenerLista(id: in int; lis: out Lista){
		if (not esperando[id]) wait(lista[id]);
		esperando[id] = false;
		lis = l[id];
	}
	
	procedure entregar(id: in int; co: in Comprobante){
		int sig;
		comp[id] = co;
		signal(comprobante[id]);
		emp.encolar(id);
		if (c.empty()) libres++;
		else{
			sig = c.desencolar();
			signal(turno[sig]);
		}
	}
End Monitor

Process Persona[id:0..N-1]::
	Lista l = ...;
	Comprobante c;
	Corralon.entrar(id, l, c);
	
Process Empleado[id: 0..E-1]::
	Comprobante c;
	Lista l;
	while (true) {
		Corralon.obtenerLista(id, l);
		c = generarComprobante(l)
		Corralon.entregar(id, c);
	}
```

c)
```
Monitor Corralon
	int libres = E;
	Cola c;
	Cola emp;
	cond turno[N];
	cond lista[E];
	bool esperando[E] = ([E] false);
	Lista l[E];
	cond comprobante[E];
	Comprobante comp[E];
	
	procedure entrar(id: in int; lis: in Lista; co: out Comprobante){
		int idE;
		if (libres == 0){
			c.encolar(id);
			wait(turno[id]);
		} else { 
			libres--;
		}
		idE = emp.pop();
		l[idE] = lis;
		esperando[idE] = true;
		signal(lista[idE])
		wait(comprobante[idE]);
		co = comp[idE];
	}
	
	procedure obtenerLista(id: in int; lis: out Lista){
		if (not esperando[id]) wait(lista[id]);
		esperando[id] = false;
		lis = l[id];
	}
	
	procedure entregar(id: in int; co: in Comprobante){
		int sig;
		comp[id] = co;
		signal(comprobante[id]);
		emp.encolar(id);
		if (c.empty()) libres++;
		else{
			sig = c.desencolar();
			signal(turno[sig]);
		}
	}
End Monitor

Process Persona[id:0..N-1]::
	Lista l = ...;
	Comprobante c;
	Corralon.entrar(id, l, c);
	
Process Empleado[id: 0..E-1]::
	Comprobante c;
	Lista l;
	while (true) {
		Corralon.obtenerLista(id, l);
		c = generarComprobante(l);
		Corralon.entregar(id, c);  // HACER
	}
```

---
**6. Existe una comisión de 50 alumnos que deben realizar tareas de a pares, las cuales son corregidas por un JTP. Cuando los alumnos llegan, forman una fila. Una vez que están todos en fila, el JTP les asigna un número de grupo a cada uno. Para ello, suponga que existe una función AsignarNroGrupo() que retorna un número “aleatorio” del 1 al 25. Cuando un alumno ha recibido su número de grupo, comienza a realizar su tarea. Al terminarla, el alumno le avisa al JTP y espera por su nota. Cuando los dos alumnos del grupo completaron la tarea, el JTP les asigna un puntaje (el primer grupo en terminar tendrá como nota 25, el segundo 24, y así sucesivamente hasta el último que tendrá nota 1). Nota: el JTP no guarda el número de grupo que le asigna a cada alumno.**

```
Monitor Comision
	int notaAct = 25;
	int cant = 0;
	cond llegamos;
	Cola alumnos;
	int grupo[] = ([50] -1);
	cond asignado[] = ([50]);
	int terminado[] = ([25] 0);
	cond termine;
	cond entregado[] = ([25]);
	Cola entregas;
	int correcciones[] = ([25]);
	
	procedure avisarLlegada(id: in int){
		cant++;
		alumnos.encolar(id)
		if (cant == 50) signal(llegamos);
	}
	
	procedure esperarLlegada(){
		if (cant < 50) wait(llegamos);
	}
	
	procedure esperarGrupo(id: in int; g: out int){
		if (grupo[id] == -1) wait (asignado[id]);
		g = grupo[id];
	}
	
	procedure asignarGrupos(){
		int prox = alumnos.deesencolar();
		grupo[prox] = AsignarNroGrupo();
		signal(asignado[prox]);
	}
	
	procedure entregarTarea(t: in Tarea; g: in int){
		if (terminado[g] == 1){
			entregas.encolar(g);
			signal(termine);
		}
		else {
			terminado[g]++;
		}
		wait(entregado[g]);
	}
	
	procedure recibirCorreccion(g: in int; t: out int){
		t = correcciones[g];
	}
	
	procedure corregirTarea(){
		if (entregas.empty()) wait(termine);
		int g;
		g = entregas.desencolar();
		correcciones[g] = notaAct;
		notaAct--;
		signal_all(entregados[g]);
	}
	
End Monitor

Process Alumno[id: 0..49]::
	int g; Tarea t; int nota;
	Comisio.avisarLlegada(id);
	Comision.esperarGrupo(id, g);
	t.realizar();
	Comision.entregarTarea(t, g);
		Comision.recibirCoreccion(g, nota);
	
Process Profesor::
	Comision.esperarLlegada();
	for i := 1 to 50 do{
		Comision.asignarGrupos();
	}
	for i := 1 to 25 do{
		Comision.corregirTarea();
	}
```

---
**7. Se debe simular una maratón con C corredores donde en la llegada hay UNA máquina expendedora de agua con capacidad para 20 botellas. Además, existe un repositor encargado de reponer las botellas de la máquina. Cuando los C corredores han llegado al inicio, comienza la carrera. Cuando un corredor termina la carrera, se dirige a la máquina expendedora, espera su turno (respetando el orden de llegada), saca una botella y se retira. Si encuentra la máquina sin botellas, le avisa al repositor para que cargue nuevamente la máquina con 20 botellas; espera a que se haga la recarga; saca una botella y se retira. Nota: mientras se reponen las botellas, se debe permitir que otros corredores se encolen.**

```
Monitor Maraton
	cond esperar;
	int esperando = 0;
	bool libre = true;
	cond pasarSiguiente;
	int esperandoAgua = 0;
	
	procedure llegar(){
		esperando++;
		if (esperando == C) signal_all(esperar);
		else wait (esperar);
	}
	
	procedure salir(){
		if (libre) libre = false;
		else{
			esperandoAgua++;
			wait(pasarSiguiente);
		}
	}
	
	procedure informarSalida(){
		if (esperandoAgua == 0) libre = true;
		else {
			esperandoAgua--; 
			signal(pasarSiguiente);
		}
	}
End Monitor

Monitor Maquina
	int cantAguas = 20;
	cond necesito;
	cond repuse;
	bool repo = false;
	
	procedure esperarAgua(){
		if (cantAguas == 0){
			repo = true;
			signal(necesito);
			wait(repuse);
		}
		cantAguas--;
	}
	
	procedure reponer(){
		if (repo == false){
			wait(necesito);
		}
		repo = false;
		cantAguas = 20;
		signal(repuse);
	}
End Monitor

Process Corredor[id:0..C-1]::
	Maraton.llegar();
	Maraton.salir();
	Maquina.esperarAgua();
	Maraton.informarSalida();
	
Process Reponedor::
	while (true){
		Maquina.reponer();
	}
```

---
**8. En un entrenamiento de fútbol hay 20 jugadores que forman 4 equipos (cada jugador conoce el equipo al cual pertenece llamando a la función DarEquipo()). Cuando un equipo está listo (han llegado los 5 jugadores que lo componen), debe enfrentarse a otro equipo que también esté listo (los dos primeros equipos en juntarse juegan en la cancha 1, y los otros dos equipos juegan en la cancha 2). Una vez que el equipo conoce la cancha en la que juega, sus jugadores se dirigen a ella. Cuando los 10 jugadores del partido llegan a la cancha, comienza el partido; juegan durante 50 minutos y, al terminar, todos los jugadores del partido se retiran (no es necesario que esperen para salir).**

```
Monitor Partido
	
```

