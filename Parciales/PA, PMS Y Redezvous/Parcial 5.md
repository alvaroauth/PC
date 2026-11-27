**Primera Fecha – 13/11/2023**

**1. En una oficina existen _100 empleados_ que envían documentos para imprimir en _5 impresoras_ compartidas. Los pedidos de impresión son procesados por orden de llegada y se asignan a la primera impresora que se encuentre libre. Implemente un programa que permita resolver el problema anterior usando PASAJE DE MENSAJES ASINCRÓNICO (PMA).**

**2. Resuelva el mismo problema anterior pero ahora usando PASAJE DE MENSAJES SINCRÓNICO (PMS).**

**3. Resuelva con ADA el siguiente problema: la página web del Banco Central exhibe las diferentes cotizaciones del dólar oficial de _20 bancos_ del país, tanto para la compra como para la venta. Existe _una tarea programada_ que se ocupa de actualizar la página en forma periódica y para ello consulta la cotización de cada uno de los 20 bancos. Cada banco dispone de una API, cuya única función es procesar las solicitudes de aplicaciones externas. La tarea programada consulta de a una API por vez, esperando a lo sumo 5 segundos por su respuesta. Si pasado ese tiempo no respondió, entonces se mostrará vacía la información de ese banco.**

1.
```
chan documentos(Documento);
Process Empleado[id:0..99]{
	Documento doc;
	while (true) {
		doc = obtenerDocumento();
		send documentos(doc);
	}
} 

Process Impresora[id:0..4]{
	Documento doc;
	while (true) {
		receive documentos(doc);
		Imprimir(doc);
	}
}
```

2.
```
Process Empleado[id:0..99]{
	Documento doc;
	while (true) {
		doc = generarDocumento();
		Coordinador!documentos(doc);
	}
}

Process Coordinador{
	Documento doc;
	Cola c; int idI;
	do Empleado[*]?documentos(doc) ->
		push(c, doc);
	[] not empty(c) ; Impresora[*]?solicitudTrabajo(idI) ->
		pop(c, doc);
		Impresora[idI]!envioTrabajo(doc);
	od
}

Process Impresora[id:0..4]{
	Documento doc;
	while (true) {
		Coordinador!solicitudTrabajo(id);
		Coordinador?envioTrabajo(doc);
		Imprimir(doc);
	}
}
```

3.
```
Procedure PaginaWeb is

	Task Tarea;

	Task Type Banco is
		Entry ConsultarCotizacion (c: OUT real; v: OUT real);
	end Banco;

	vBancos: array (1..20) of Banco;

	Task Body Tarea is
		cot, ven: array (1..20) of real;
		c, v: real;
	begin
		loop
			for i in 1..20 loop
				select
					vBancos(i).ConsultarCotizacion(c, v);
					cot(i) := c;
					ven(i) := v;
				or delay 5.0;
					cot(i) := -1.0;   -- vacío
					ven(i) := -1.0;
				end select;
			end loop;
			actualizarPagina(cot, ven);
		end loop;
	end Tarea;

	Task Body Banco is
	begin
		loop
			accept ConsultarCotizacion (c: OUT real; v: OUT real) do
				c := obtenerCotiCompra();
				v := obtenerCotiVenta();
			end ConsultarCotizacion;
		end loop;
	end Banco;

Begin
	null;
End PaginaWeb;
```

