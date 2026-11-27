**1. En una oficina existen 100 empleados que envían documentos para imprimir en 5 impresoras compartidas. Los pedidos de impresión son procesados por orden de llegada y se asignan a la primera impresora que se encuentre libre:**

**a) Implemente un programa que permita resolver el problema anterior usando PMA.**

**b) Resuelva el mismo problema anterior pero ahora usando PMS.**

a)
```
chan pedido(Documento);

Process Empleado[id:0..99]{
	Documento doc;
	while (true) {
		doc = obtenerDocumento();
		send pedido(doc);
	}
}

Process Impresora[id:0..4]{
	Documento doc;
	while (true) {
		receive pedido(doc);
		Imprimir(doc);
	}
}
```

b)
```
Process Empleado[id:0..99]{
	Documento doc;
	while (true){
		doc = obtenerDocumento();
		Coordinador!documentos(doc);
	}
}

Process Coordinador {
	Cola c;
	Documento doc;
	int idI;
	do Empleado[*]?documentos(doc) ->
		push(c, doc);
	[] not empty(c) ; Impresora[*]?peticion(idI);
		pop(c, doc);
		Impresora[idI]!imprimir(doc);
	od
}

Process Impresora[id:0..4]{
	Docuemnto doc;
	while (true) {
		Coordinador!peticion(id);
		Coordinador?imprimir(doc);
		Imprimir(doc);
	}
}
```

---
**2. Resolver el siguiente problema con PMS. En la estación de trenes hay una terminal de SUBE quedebe ser usada por P personas de acuerdo con el orden de llegada. Cuando la persona accede a la terminal, la usa y luego se retira para dejar al siguiente. Nota: cada Persona usa sólo una vez la terminal.**

```
Process Persona[id:0..P-1]{
	Coordinador!peticion(id);
	Coordinador?miTurno();
	usarTerminal();
	Coordinador!termine();
}

Process Coordinador(){
	int cant = 0, fin = 0;
	Cola c; boolean libre = true;
	int id;
	
	do cant < P ; Persona[*]!peticion(id) ->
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
**3. Resolver el siguiente problema con PMA. En un negocio de cobros digitales hay P personas que deben pasar por la única caja de cobros para realizar el pago de sus boletas. Las personas son atendidas de acuerdo con el orden de llegada, teniendo prioridad aquellos que deben pagar menos de 5 boletas de los que pagan más. Adicionalmente, las personas embarazadas tienen prioridad sobre los dos casos anteriores. Las personas entregan sus boletas al cajero y el dinero de pago; el cajero les devuelve el vuelto y los recibos de pago.**

```
chan aviso(int);
chan embarazada(int, Boleta);
chan menosdecinco(int, Boleta);
chan normal(int, Boleta);
chan ryv[P](Recibo, double);

Procedure Persona[id:0..P-1]{
	Boleta b; double vuelto; Recibo r;
	bool embarazada = isEmbarazada();
	int cantBoletas = getCantBoletas();
	if (embarazada)
		send embarazada(id, b);
	else if (cantBoletas < 5)
		send menosdecinco(id, b);
	else
		send normal(id, b);
	send aviso(1);
	receive ryv[id](r, v);
}

Procedure Cajero {
	Boleta b;
	Recbio r;
	double v;
	int aux, idP;
	for i := 0 to P-1 {
		receive aviso(aux);
		if (not empty(embarazada)) ->
			receive embarazada(idP, b);
		[] (empty(embarazada)) and (not empty(menosdecinco)) ->
			receive menosdecinco(idP, b);
		[] (empty(embarazada)) and (empty(menosdecinco)) and (not empty(normal)) ->
			receive normal(idP, b);
		fi;
		r, v = pagarBoleta(b);
		send ryv[idP](r, v);
	}
}
```

---
**1. Resolver el siguiente problema. La página web del Banco Central exhibe las diferentes cotizaciones del dólar oficial de 20 bancos del país, tanto para la compra como para la venta. Existe una tarea programada que se ocupa de actualizar la página en forma periódica y para ello consulta la cotización de cada uno de los 20 bancos. Cada banco dispone de una API, cuya única función es procesar las solicitudes de aplicaciones externas. La tarea programada consulta de a una API por vez, esperando a lo sumo 5 segundos por su respuesta. Si pasado ese tiempo no respondió, entonces se mostrará vacía la información de ese banco**

```ada
Procedure PaginaWeb is
	
	Task Tarea;
	
	Task Type Banco is
		Entry pedirCotizacion(c: OUT float; v: OUT float);
	end Banco;
	
	vBanco: array (1..20) of Banco;
	
	Task Body Tarea is
		compra, venta: array (1..20) of float;
		c, v: float;
	begin
		loop
			for i in 1..20 loop
				select
					vBanco(i).pedirCotizacion(c, v);
				or delay 5.0;
					c := -1.0;
					v := -1.0;
				end select;
				compra(i) := c;
				venta(i) := v;
			end loop;
			actualizarPagina(compra, venta);
		end loop;
	end Tarea;
	
	Task Body Banco is
	begin
		loop
			accept pedirCotizacion(c: OUT float; v: OUT float) do
				c := cotizacionCompra();
				v := cotizacionVenta();
			end pedirCotizacion;
		end loop;
	end Banco;
	
Begin
	null;
End PaginaWeb;
```

---
**2. Resolver el siguiente problema. En un negocio de cobros digitales hay P personas que deben pasar por la única caja de cobros para realizar el pago de sus boletas. Las personas son atendidas de acuerdo con el orden de llegada, teniendo prioridad aquellos que deben pagar menos de 5 boletas de los que pagan más. Adicionalmente, las personas ancianas tienen prioridad sobre los dos casos anteriores. Las personas entregan sus boletas al cajero  el dinero de pago; el cajero les devuelve el vuelto y los recibos de pago.**

```ada
Procedure Negocio is
	
	Task Caja is
		Entry atenderE(b: IN Boletas; pago: IN float; r: OUT Recibos; vuelto: OUT float);
		Entry atender5(b: IN Boletas; pago: IN float; r: OUT Recibos; vuelto: OUT float);
		Entry atenderN(b: IN Boletas; pago: IN float; r: OUT Recibos; vuelto: OUT float);
	end Caja;
	
	Task Type Persona;
	
	vPersonas: array (1..P) of Persona;
	
	Task Body Caja is
	begin
		loop
			select
				accept atenderE(b: IN Boletas; pago: IN float; r: OUT Recibos; vuelto: OUT float) do
					vuelto := pagar(pago);
					r := generarRecibos(b);
				end AtenderE;
			or
				when (AtenderE'count = 0) =>
					accept atender5(b: IN Boletas; pago: IN float; r: OUT Recibos; vuelto: OUT float) do
						vuelto := pagar(pago);
						r := generarRecibos(b);
					end Atender5;
			or
				when ((AtenderE'count = 0) and (Atender5'count = 0)) =>
					accept atenderN(b: IN Boletas; pago: IN float; r: OUT Recibos; vuelto: OUT float) do
						vuelto := pagar(pago);
						r := generarRecibos(b);
					end AtenderN;
			end select;
		end loop;
	end Caja;
	
	Task Body Persona is
		p, v: float;
		b: Boletas;
		r: Recibos;
		emb: boolean;
		cant: integer;
	begin
		emb := soyEmbarazada();
		b := obtenerBoletas();
		cant := cantidadBoletas(b);
		pago := obtenerPago();
		if (emb) then
			Caja.AtenderE(b, p, r, v);
		else if (cant < 5) then
			Caja.Atender5(b, p, r, v);
		else
			Caja.AtenderN(b, p, r, v);
		end if;
	end Persona;
	
Begin
	null;
End Negocio;
```

---
**3. Resolver el siguiente problema. La oficina central de una empresa de venta de indumentaria debe calcular cuántas veces fue vendido cada uno de los artículos de su catálogo. La empresa se compone de 100 sucursales y cada una de ellas maneja su propia base de datos de ventas. La oficina central cuenta con una herramienta que funciona de la siguiente manera: ante la consulta realizada para un artículo determinado, la herramienta envía el identificador del artículo a las sucursales, para que cada una calcule cuántas veces fue vendido en ella. Al final del procesamiento, la herramienta debe conocer cuántas veces fue vendido en total, considerando todas las sucursales. Cuando ha terminado de procesar un artículo comienza con el siguiente (suponga que la herramienta tiene una función generarArtículo() que retorna el siguiente ID a consultar). 
Nota: maximizar la concurrencia. Existe una función ObtenerVentas(ID) que retorna la cantidad de veces que fue vendido el artículo con identificador ID en la base de la sucursal que la llama.**

```ada
Procedure OficinaCentral is
	
	Task Herramienta is
		Entry PedirProducto(id: OUT integer);
		Entry Cantidad(cant: IN integer);
		Entry Sig;
	end Herramienta
	
	Task Type Sucursal;
	
	vSucursales: array (1..100) of Sucursal;
	
	Task Body Herramienta is
		Cola c;
		aux, total: integer;
		prod: integer;
	begin
		loop
			total := 0;
			prod := generarArticulo();
			for i in 1..200 loop
			select
				accept PedirProducto(id: OUT integer) do
					id := prod;
				end PedirProducto;
			or
				accept Cantidad(cant: IN integer) do
					aux := cant;
				end Cantidad;
				total := total + aux;
			end loop;
			push(c, prod, total);
			for i in 1..100 loop
				accept Sig;
			end loop; 
		end loop;
	end Herramienta;
	
	Task Sucursal is
		prod: integer;
		cant: integer;
	begin
		loop
			Herramienta.PedirProducto(prod);
			cant := ObtenerVentas(prod);
			Herramienta.Cantidad(cant);
			Herramienta.sig;
		end loop;
	end Sucursal;
	
Begin
	null;
End OficinaCentral;
```
