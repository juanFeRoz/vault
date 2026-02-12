#paralela 
## Proyecto TOP500
Ranking publicado dos veces al año que clasifica los 500 supercomputadoras no distribuido. La métrica principal es **HPL** (LINBACK) mide los [[FLOPS]] sostenidos resolviendo Ax = b denso. En el TOP500 hay rankings complementario como el GREEN500.

## ¿Que mide cada benchmark?
- [[HPL]]: Resuelve Ax = b (sistema denso, FP64). 
	- Bound por CÓMPUTO
	- Altamente paralelizable
	- Buen uso de caché
- [[HPCG]]: Gradientes conjugados (matriz dispersa, FP64)
	- Bound por MEMORIA
	- Acceso irregular
	- Mal uso de caché
- Cargas reales: Clima, genómica, IA
	- Mixto (cómputo + I/O + red)
	- Diversos patrones
	- Precision variada
	- Dependencia de datos variable