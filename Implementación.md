# Descripción de las estructuras de datos desarrolladas

## Lista enlazada

> Estructura de datos que permite almacenar nodos, los cuales tendrán referencia a los nodos siguiente y anterior, además posee nodos que hacen referencia al primer nodo de la lista(head) y el ultimo nodo de la lista(tail). Esta lista almacena la información de las variables VSPtr.

## Nodo

> Estructura de datos que puede almacenar datos como, espacio de memoria, id, cantidad referencias. Además de tener referencias al nodo anterior y siguiente.

## VSPtr
> Estructura de datos que almacena un dato y su id. Esta es utilizada para gestionar la memoria mediante un garbage collector. 


# Descripción de algoritmos desarrollados

## Garbage Collector

> Este algoritmo se encarga de almacenar los VSPtr en una lista enlazada, la cual mantiene en sus nodos los datos  del VSPtr, además de asignarle una id y un contador de referencias llega a -1 (esto para evitar que un nodo recien creado se dereferencie antes de aumentar su contador) se libera la memoria del dato y del nodo, evitando memory leaks.

## Servidor

> Para este algoritmo, se utilizaron `Sockets`, donde la biblioteca actúa como Cliente y el Servidor, contiene todas las funcionalidades requeridas, como remote memory y garbage collector.