**Parcial – 25/11/2024**

**1. La UNLP está organizando su maratón anual y _P personas_ que deben pasar a retirar su remera y chip antes de la carrera. Para ello, los corredores deben dirigirse al edificio de Rectorado, donde habrá _un organizador_ que los atenderá. Los corredores son atendidos de acuerdo con el orden de llegada, teniendo prioridad los corredores ancianos sobre los jóvenes y adultos. Adicionalmente, los corredores con discapacidad tienen prioridad sobre todos los anteriores. Para ser atendidos, los corredores entregan su DNI al organizador, quien como respuesta les entrega la remera oficial y el chip asociado. Implemente un programa que permita resolver el problema anterior usando PMA. _Notas:_ para conocer su prioridad, cada corredor puede llamar a la función _obtenerPrioridad()_, la cual retorna 0 si la persona tiene alguna discapacidad, 1 si es anciana, o 2 en otro caso; la función _obtenerRyC(dni)_ retorna la remera y el chip asociado para el DNI recibido como entrada; la función _obtenerDNI()_ retorna el DNI para el corredor que la invoca.**

**2. Las unidades postales (UP) son sucursales de correo que se ocupan habitualmente de recibir y entregar paquetes. En particular, la UP 16 sólo se ocupa de entregar paquetes a las personas que se presentan a retirarlos y cuenta con _un único empleado_. Como los clientes pueden tener que esperar para su atención, muchos aprovechan la plaza que está frente a la UP16 para hacer ejercicio. Los clientes son atendidos por orden de llegada y se dividen en dos clases: los clientes "pacientes" que esperan a lo sumo 10 minutos a que el empleado los atienda y, pasado ese plazo, dan una vuelta a la plaza; y los clientes "ansiosos" que exigen atención inmediata y sino se van a dar una vuelta a la plaza. Más allá del tipo de cliente, luego de 3 intentos sin lograr que lo atiendan, el cliente se retira sin el paquete. El proceso de atención consiste en que el empleado le entrega un paquete al cliente, dado el código QR provisto por éste. Implemente un programa que permita modelar el funcionamiento de la UP 16 usando ADA, asumiendo que hay _N1 clientes "pacientes"_ y _N2 clientes "ansiosos"_, y que todos retiran un único paquete. Además, asuma que no habrá códigos QRs erróneos ni paquetes faltantes. _Notas:_ la función _obtenerQR()_ retorna el código QR asociado al cliente que la invoca; _obtenerPaquete(qr)_ retorna el paquete asociado al QR recibido como entrada; la función _caminata()_ modela la vuelta a la plaza.**

1.
```
chan d(int, int);
chan a(int, int);
chan n(int, int);
chan elementos(Remera, Chip);

Process Corredor[id:0..N-1]{
	int prio; int dni;
	prio = obtenerPrioridad();
	if (prio == 0)
		send d(id, dni);
	else if (prio == 1)
		send a(id, dni);
	else 
		send n(id, dni);
	send aviso(1);
	receive elementos[id](remera, chip)
}

Process Organizador {
	int aux;
	while (true) {
		receive aviso(aux);
		if not empty(d) ->
			receive d(idC, dni);
		[] empty(d) and not empty(a) ->
			receive a(idC, dni);
		[] empty(d) and empty(a) and not empty(n) ->
			receive n(idC, dni);
		fi
		remera, chip = obtenerRyC(dni);
		send elementos[idC](remera, chip)
	}
}
```

2.
```ada
Procedure UP16 is
	
	Task Empleado is
		Entry RecibirPedido(qr: IN QR; p: OUT Paquete);
	end Empleado;
	
	Task Type ClientePaciente;
	Task Type ClienteAnsioso;
	
	vcp: array (1..N1) of ClientePaciente;
	vca: array (1..N2) of ClienteAnsioso;
	
	Task Body Empleado is
		qr: QR;
		p: Paquete;
	begin
		loop
			accept RecibirPedido(qr: IN QR; p: OUT Paquete) do
				p := obtenerPaquete(qr);
			end RecibirPedido;
		end loop
	end Empleado
	
	Task Body ClientePaciente is
		qr: QR;
		p: Pedido;
		contador: integer;
	begin
		contador := 0;
		qr := obtenerQR;
		while (contador < 3) loop
			select
				Empleado.RecibirPedido(qr, p);
				contador := 3;
			or delay 600.0
				caminata();
				contador := contador + 1;
			end select
		end loop
	end ClientePaciente;
	
	Task Body ClienteAnsioso is
		qr: QR;
		p: Pedido;
		contador: integer;
	begin
		contador := 0;
		qr := obtenerQR;
		while (contador < 3) loop
			select
				Empleado.RecibirPedido(qr, p);
				contador := 3;
			else
				caminata();
				contador := contador + 1;
			end select;
		end loop;
	end ClienteAnsioso;

Begin
	null;
End UP16;
```