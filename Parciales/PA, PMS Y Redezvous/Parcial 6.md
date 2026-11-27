**Primera Fecha – 08/11/2022**

**1. Resolver con PMA el siguiente problema. Se debe modelar el funcionamiento de una casa de venta de repuestos automotores, en la que trabajan _V vendedores_ y que debe atender a _C clientes_. El modelado debe considerar que: (a) cada cliente realiza un pedido y luego espera a que se lo entreguen; y (b) los pedidos que hacen los clientes son tomados por cualquiera de los vendedores. Cuando no hay pedidos para atender, los vendedores aprovechan para controlar el stock de los repuestos (tardan entre 2 y 4 minutos para hacer esto). _Nota:_ maximizar la concurrencia.**

**2. Resolver con ADA el siguiente problema. Se quiere modelar el funcionamiento de un banco, al cual llegan clientes que deben realizar un pago y llevarse su comprobante. Los clientes se dividen entre los regulares y los premium, habiendo _R clientes regulares_ y _P clientes premium_. Existe _un único empleado_ en el banco, el cual atiende de acuerdo al orden de llegada, pero dando prioridad a los premium sobre los regulares. Si a los 30 minutos de llegar un cliente regular no fue atendido, entonces se retira sin realizar el pago. Los clientes premium siempre esperan hasta ser atendidos.**

1.
```
chan pedidos(int, Pedido);
chan entregas[C](Entrega);
chan solicitud(int);
chan asignado[V](bool, int, Pedido);

Process Cliente[id:0..C-1]{
	Pedido p; Entrega e;
	p = obtenerPedido();
	send pedidos(id, p);
	receive entregas[id](e);
}

Process Coordinador {
	Pedido ped;
	int idC, idV;
	while (true) {
		receive solicitud(idV);
		if (empty(pedidos)) {
			send asignado[idV](false, -1, null);
		}
		else {
			receive pedidos(idC, ped);
			send asignado[idV](true, idC, ped);
		}
	}
}

Process Vendedor[id:0..V-1]{
	Pedido p; Entrega e;
	int idC; int del;
	bool hayPedido;
	while (true){
		send solicitud(id);
		receive asignado[id](hayPedido, idC, p);
		if (hayPedido) {
			e = resolver(p);
			send entregas[idC](e);
		}
		else {
			random(del, 120, 240);
			delay(del);
		}
	}
}
```

2.
```
Procedure Banco is

	Task Empleado is
		Entry RecibirRegular (p: IN Pago; c: OUT texto);
		Entry RecibirPremium (p: IN Pago; c: OUT texto);
	end Empleado;

	Task Type ClienteRegular;
	Task Type ClientePremium;

	vRegular: array (1..R) of ClienteRegular;
	vPremium: array (1..P) of ClientePremium;

	Task Body Empleado is
	begin
		loop
			select
				accept RecibirPremium (p: IN Pago; c: OUT texto) do
					c := generarComprobante(p);
				end RecibirPremium;
			or
				when (RecibirPremium'count = 0) =>
					accept RecibirRegular (p: IN Pago; c: OUT texto) do
						c := generarComprobante(p);
					end RecibirRegular;
			end select;
		end loop;
	end Empleado;

	Task Body ClienteRegular is
		p: Pago;
		c: texto;
	begin
		p := pagar();
		select
			Empleado.RecibirRegular(p, c);
		or
			delay 1800.0;    -- 30 minutos
			null;
		end select;
	end ClienteRegular;

	Task Body ClientePremium is
		p: Pago;
		c: texto;
	begin
		p := pagar();
		Empleado.RecibirPremium(p, c);
	end ClientePremium;

Begin
	null;
End Banco;
```

