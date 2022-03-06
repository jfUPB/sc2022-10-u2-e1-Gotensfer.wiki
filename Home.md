Sustentación del parcial

La lógica con la cual se resolvió el parcial fue la siguiente:

Para la función `getArray()`
1) Pedir por terminal el tamaño de `parr` y asignarlo en `parr->size`
2) Reservar el correcto espacio de memoria de `parr` en el heap (Con `malloc`)
3) Entrar en un ciclo para recorrer cada espacio de memoria de `parr`
4) Pedir en cada iteración del ciclo en la terminal el valor del elemento a ingresar y guardarlo en el espacio de memoria correspondiente (`parr[i]`)

Para la función `arrayCommon()`
1) Reservar inicialmente un espacio de memoria tipo `int`
2) Declarar el tamaño de `arrOut` que mas adelante se pondrá, en `arrOut->size`
3) Hacer un ciclo para recorrer cada elemento de `arrIn1`
4) De cada elemento de `arrIn1`, realizar otro ciclo con cada elemento de `arrIn2` para hacer una comparación
5) La comparación pregunta si `arrIn1[i]` es igual a `arrIn2[j]` para hallar si son comunes o no
6) Si son comunes, se va a hacer un ciclo para comparar que este elemento común no está repetido en `arrOut`, si no está repetido se aumenta el tamaño de `arrOut` y se agrega el elemento común a `arrOut`. Si no son comunes no pasa nada y continua el ciclo
7) Al final de realizar todos los ciclos, se pone el tamaño correcto de `arrOut->size` y se reserva el espacio de memoria correcto para `arrOut`, como ya habia un espacio reservado originalmente, se usa `realloc` para cambiar por el nuevo espacio de memoria

El mayor problema que tenia era la confusión con los operadores & y *, varias veces era tipo "uhhh, cual es el que uso?", y tuve un mini choque al darme cuenta que los booleanos no estaban nativamente definidos, tonces toco usar el trucazo de hacer la analogia con 1 y 0, que pues es lo mismo pero aja

Encontré que usar C es algo incomodo, pero eso es porque ya me acostumbre a otros lenguajes de alto nivel jskaskj
