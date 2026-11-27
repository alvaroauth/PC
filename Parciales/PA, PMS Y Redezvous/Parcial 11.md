**Parcial – 04/12/2023**

**1. Resolver con PMS. En la estación de trenes hay _una terminal de SUBE_ que debe ser usada por _P personas_ de acuerdo con el orden de llegada. Cuando la persona accede a la terminal, la usa y luego se retira para dejar al siguiente. _Nota:_ cada Persona usa sólo una vez la terminal.**

**2. En un negocio de cobros digitales hay _P personas_ que deben pasar por la _única caja_ de cobros para realizar el pago de sus boletas. Las personas son atendidas de acuerdo con el orden de llegada, teniendo prioridad aquellos que deben pagar menos de 5 boletas de los que pagan más. Adicionalmente, las personas embarazadas y los ancianos tienen prioridad sobre los dos casos anteriores. Las personas entregan sus boletas al cajero y el dinero de pago; el cajero les devuelve el vuelto y los recibos de pago. Implemente un programa que permita resolver el problema anterior usando ADA.**

1.
```
Process Persona[id:0..P-1]{
	Coordinador!llegue(id);
	Coordinador?permiso();
	
	usarTerminal();
	
	Coordinador!termine();
}

Process Coordinador {
	int id, cant = 0, fin = 0;
	Cola c; bool libre = true;
	do cant < P ; Persona[*]?llegue(id) ->
		if (libre){
			libre = false;
			Persona[id]!permiso();
		}
		else
			push(c, id);
		cant++;
	[] fin < P ; Persona[*]?termine() ->
		if (empty(c))
			libre = true;
		else {
			pop(c, id);
			Persona[id]!permiso();
		}
		fin++;
	od
}
```

2.
```

```