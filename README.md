# ⚡ Batalla de Hawkins

> **Asignatura**: Programación Avanzada — UAH  
> **Curso**: 2024-25  
> **Stack**: Java · RMI · Multithreading · NetBeans

## Descripción

Simulación concurrente distribuida de una batalla inspirada en Stranger Things.
El sistema enfrenta dos bandos en tiempo real sobre una arquitectura cliente-servidor
distribuida mediante Java RMI.

## Arquitectura
Cliente (Bando A / Bando B)
│
│ Java RMI
▼
Servidor Central
│
├── GestorBatalla     (coordinación global)
├── GestorPersonajes  (estado compartido)
└── GestorRondas      (sincronización de turnos)

## Conceptos aplicados

- **Java RMI**: comunicación entre procesos remotos
- **Multithreading**: hilos concurrentes por personaje/bando
- **Sincronización**: `synchronized`, `ReentrantLock`, detección de deadlocks
- **Patrones**: Observer para notificación de eventos de batalla

## Estructura del proyecto

src/
├── servidor/
│   ├── GestorBatalla.java
│   ├── GestorPersonajes.java
│   └── GestorRondas.java
├── cliente/
│   ├── ClienteBandoA.java
│   └── ClienteBandoB.java
├── modelo/
│   └── Personaje.java
└── interfaces/
└── IBatalla.java        ← interfaz RMI

## Ejecución

```bash
# 1. Compilar
javac -cp . src/**/*.java

# 2. Iniciar RMI registry
rmiregistry &

# 3. Arrancar servidor
java servidor.ServidorBatalla

# 4. Conectar clientes
java cliente.ClienteBandoA
java cliente.ClienteBandoB
```
