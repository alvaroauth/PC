**Parcial – 18/12/2023**

**1. Resolver con PASAJE DE MENSAJES ASINCRÓNICO (PMA) el siguiente problema. En un negocio de cobros digitales hay _P personas_ que deben pasar por la _única caja_ de cobros para realizar el pago de sus boletas. Las personas son atendidas de acuerdo con el orden de llegada, teniendo prioridad aquellos que deben pagar menos de 5 boletas de los que pagan más. Adicionalmente, las personas embarazadas tienen prioridad sobre los dos casos anteriores. Las personas entregan sus boletas al cajero y el dinero de pago; el cajero les devuelve el vuelto y los recibos de pago.**

**2. Resolver con ADA el siguiente problema. La oficina central de una empresa de venta de indumentaria debe calcular cuántas veces fue vendido cada uno de los artículos de su catálogo. La empresa se compone de _100 sucursales_ y cada una de ellas maneja su propia base de datos de ventas. La oficina central cuenta con una herramienta que funciona de la siguiente manera: ante la consulta realizada para un artículo determinado, la herramienta envía el identificador del artículo a cada una de las sucursales, para que cada uno de éstas calcule cuántas veces fue vendido en ella. Al final del procesamiento, la herramienta debe conocer cuántas veces fue vendido en total, considerando todas las sucursales. Cuando ha terminado de procesar un artículo comienza con el siguiente (suponga que la herramienta tiene una función _generarArtículo_ que retorna el siguiente ID a consultar). _Nota:_ maximizar la concurrencia. Supongo que existe una función _ObtenerVentas(ID)_ que retorna la cantidad de veces que fue vendido el artículo con identificador ID en la base de datos de la sucursal que la llama.**

1.
```
chan embarazadas(int, Boleta, real);
chan menosdecinco(int, Boleta, real);
chan normal(int, Boleta, real);
chan aviso();
chan vuelto[P](Recibo, real);

Process Persona[id: 0..P-1] {
	bool emb; int cant;
	Boleta b; real p;
	Recibo r; real v;
	emb = getEmbarazada();
	cant = getCant();
	b = obtenerBoleta();
	p = obtenerPago();
	if (emb) {
		send embarazadas(id, b, p);
	} else if (cant < 5) {
		send menosdecinco(id, b, p);
	} else {
		send normal(id, b, p);
	}
	send aviso();
	receive vuelto[id](r, v);
}

Process Caja {
	real p, v;
	Boleta b;
	Recibo r;
	int idP;
	while (true) {
		receive aviso();
		if not empty(embarazadas) ->
			receive embarazadas(idP, b, p);
		[] empty(embarazadas) and not empty(menosdecinco) ->
			receive menosdecinco(idP, b, p);
		[] empty(embarazadas) and empty(menosdecinco) and not empty(normal) ->
			receive normal(idP, b, p);
		fi
		r, v = generarCobro(b, p);
		send vuelto[idP](r, v);
	}
}
```

2.
```

```