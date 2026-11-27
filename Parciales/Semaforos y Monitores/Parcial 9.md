
1)
```
int cantidad = 1000000;
int divisiones = cantidad div 4;
char v[cantidad]; 
sem mutexC = 1;
sem mutexF = 1;
sem term = 1;
int terminaron = 0;
int totalC = 0;
int totalF = 0;
sem barrera = 0;

Process Worker[id:0..3]{
	int f = 0; int c = 0;
	int ini = id * divisiones;
	int fin = ini + divisiones - 1;
	for i := ini to fin do{
		if (v[i] == 'C') c++;
		else if (v[i] == 'F') f++;
	}
	P(mutexC);
	totalC += c;
	V(mutexC);
	P(mutexF);
	totalF += f;
	V(mutexF);
	P(term);
	terminaron++;
	if (terminaron == 4) for i := 0 to 3 do V(barrera);
	V(term);
	P(barrera);
	Informar(totalC, totalF);
}
```

2)
```
bool libre = true;
sem turno[id] = ([N] 0);
Cola c;
sem mutex = 1;

Process Barco[id:0..B-1]{
	int sig;
	P(mutex);
	if (libre){
		libre = false;
		V(mutex);
	} else {
		push(c, id);
		V(mtuex);
		P(turno[id]);
	}
	
	DESCARGAR();
	
	P(mutex);
	if (empty(c)) libre = true;
	else{
		pop(c, id);
		V(turno[sig]);
	}
	V(mutex);
}
```