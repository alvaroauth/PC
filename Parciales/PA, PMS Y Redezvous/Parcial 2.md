**Parcial – 04/11/2024**

**1. Las unidades postales (UP) son sucursales de correo que se ocupan habitualmente de recibir y entregar paquetes. En particular, la UP 16 sólo se ocupa de entregar paquetes a las personas que se presentan a retirarlos. Los clientes son atendidos por orden de llegada por el primer empleado que se encuentre libre. Al solicitar atención, el cliente le muestra un código QR al empleado que lo atiende, el cual le entrega el paquete como respuesta. Implemente un programa que permita modelar el funcionamiento de la UP 16 usando PMA, asumiendo que hay _N clientes_ que retiran un único paquete y _3 empleados_ para atenderlos. Además, asuma que no habrá códigos QR erróneos ni paquetes faltantes. _Notas:_ la función _obtenerQR(idCliente)_ retorna el código QR asociado al identificador de cliente recibido como entrada. De forma similar, _obtenerPaquete(qr)_ retorna el paquete asociado al QR recibido como entrada.**

**2. Resuelva el mismo problema anterior pero ahora usando PMS.**

**3. El problema _WordCount_ consiste en calcular la cantidad de veces que aparece una palabra determinada en una porción, documento o archivo de texto. Implemente una solución a _WordCount_ en ADA, considerando que se cuenta con una base de datos de texto distribuida en _N partes_. Además, existe un _administrador_ que determina la palabra que se desea buscar y se la envía a las N tareas contadoras para que la busquen en la parte de la base de texto que poseen. Finalmente, el administrador calcula la cantidad total de apariciones. _Notas:_ las tareas contadoras cuentan con la función _contarPalabras(pal)_, la cual retorna la cantidad de veces que aparece la palabra _pal_ en su parte de la base de datos. El administrador cuenta con la función _obtenerPalabra()_ que retorna la palabra a buscar. El problema se resuelve una única vez y su solución debe maximizar la concurrencia.**

1.
```
chan tengoQR(int, qr);
chan paquetes(Paquete);

Process Cliente[id:0..N-1]{
	qr q; Paquete p;
	q = obtenerQR(id);
	send tengoQR(id, q);
	receive paquetes[id](p);
}

Process Empleado[id:0..2]{
	int idC, qr q;
	Paquete p;
	while (true){
		receive tengoQR(idC, q)
		p = obtenerPaquete(q);
		send paquetes[id](p);
	}
}
```

2.
```
Process Cliente[id:0..N-1]{
	qr q; Paquete p;
	q = obtenerQR(id);
	Coordinador!envioQR(id, q);
	Empleado[*]?recibirPaquete(p);
}

Process Coordinador {
	Cola c;
	int idC, idE;
	qr q;
	do Cliente[*]?envioQR(idC, q) ->
		push(c, idC, q);
	[] not empty(c) ; Empleado[*]?solicitud(idE) ->
		pop(c, idC, q);
		Empleado[idE]!envioSolicitud(idC, q);
	od
}

Process Empleado[id:0..2]{
	int idC;
	qr q;
	Paquete p;
	while (true){
		Coordinador!solicitud(id);
		Coordinador?envioSolicitud(idC, q);
		p = obtenerPaquete(q);
		Cliente[idC]!recibirPaquete(p);
	}
}
```

3.
```ada
Procedure WordCount is

	Task Admin is
		Entry PedirPalabra(pal: OUT texto);
		Entry Resultado(cant: IN integer);
	end Admin;;
	
	Task Type Contador;
	
	vContadores: array(1..N) of Contador;
	
	Task Body Admin is
		p: texto;
		total: integer;
		aux: integer;
	begin
		p := generarPalabra();
		total := 0;
		for i in (1 .. 2*N) loop
			select
				accept PedirPalabra(pal: OUT texto) do
					pal := p;
				end PedirPalabra;
			or
				accept Resultado(cant: IN integer) do
					aux := cant;
				end Resultado;
				total := total + aux;
			end select;
		end loop;
	end Admin;
	
	Task Contador is
		cant: integer;
		p: texto;
	begin
		Admin.PedirPalabra(p);
		cant := buscarPalabra(p);
		Admin.Resultado(cant);
	end Contador;

Begin
	null;
End WordCount;
```