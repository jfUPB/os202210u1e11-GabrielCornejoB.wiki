# Sustentación parcial 1 Sistemas operativos

### ¿Qué elementos se encuentran en el heap?
En el heap estarán todos los elementos en los que reservamos memoria con la función malloc, los cuales son:
* Cada evento que creemos
* La lista de eventos

### ¿Qué elementos se encuentran en el stack?
En el stack irán todos los elementos que tenemos dentro de las funciones, estos desaparecen cuando salimos del método.
* Variables tipo String, int, char, etc...
* Eventos temporales creados para hacer comparaciones o iterar en la lista

***


Imágenes de como se vería la memoria a la hora de crear una EventList y adicionar y remover eventos a la misma.
### Creación de la EventList
<img width="401" alt="CreateEventList" src="https://user-images.githubusercontent.com/60531343/153629306-c0f6dafe-ae4e-4097-a51c-e7a6fad43efe.png">


***

### Adicionamos un evento
<img width="398" alt="AddEventEmptyList" src="https://user-images.githubusercontent.com/60531343/153629332-55d99c70-eb3a-4fee-8361-1158ba3ca47b.png">

***

### Adicionamos otro evento
<img width="400" alt="AddEvent" src="https://user-images.githubusercontent.com/60531343/153629351-7ed1a2be-7572-4da2-9107-4c7be105d0cc.png">

***

### Eliminamos un evento
<img width="394" alt="RemoveEvent" src="https://user-images.githubusercontent.com/60531343/153629394-f0c26713-ee96-4555-b12e-66b08289354a.png">

***

### Eliminamos el ultimo evento
<img width="400" alt="RemoveEventLast" src="https://user-images.githubusercontent.com/60531343/153629419-31941d0b-6e0d-41c3-9d44-aaf04b0ad718.png">

***

### Estado final de la EventList vacía
<img width="406" alt="emptyList" src="https://user-images.githubusercontent.com/60531343/153629443-4ec803e0-9e59-4f9e-a67b-3712c18ff85c.png">

***

Profe se me había olvidado ponerte el output de valgrind, este cambio lo estoy colocando el domingo, te lo anexo a continuación:

[Parcial1_output_valgrind.txt](https://github.com/jfUPB/os202210u1e11-GabrielCornejoB/files/8055636/Parcial1_output_valgrind.txt)
