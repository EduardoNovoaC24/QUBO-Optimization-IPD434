# FALQON para QUBO–Partición: implementación, reducción de costo y extensiones con heurísticas

Implementación y extensión del protocolo **FALQON** (Feedback-based ALgorithm for Quantum OptimizatioN) aplicado a problemas de optimización combinatoria formulados como **QUBO**, con foco en reducir el costo computacional de la simulación y explorar heurísticas para evitar estancamientos.

## Descripción general

FALQON es un algoritmo cuántico variacional *sin optimización clásica de parámetros*: en su lugar, usa una ley de retroalimentación (feedback) para ajustar en cada paso de tiempo la intensidad de un Hamiltoniano impulsor, guiando la evolución del estado cuántico hacia el estado fundamental de un Hamiltoniano de problema \(H_p\).

Este proyecto parte de una implementación base (simulación exacta vía exponenciación matricial densa) y la extiende en tres direcciones:

1. **Reducción del costo computacional** mediante *Strang splitting* (Trotter simétrico de 2º orden), evitando la exponenciación densa de matrices \(2^n \times 2^n\) en cada paso.
2. **Optimización automática de hiperparámetros** (\(dt\), \(w\), tiempo total \(T\)) usando optimización bayesiana (Optuna, sampler TPE).
3. **Heurísticas de escape de estancamientos** (*random kicks* y *reference perturbation*) para mejorar la probabilidad de alcanzar el estado fundamental.

El problema base es el **Number Partitioning Problem** (8 qubits), y se incluye además una extensión a **MaxCut** sobre un grafo, reutilizando toda la infraestructura de simulación acelerada.

## Contenido del notebook

| Sección | Descripción |
|---|---|
| Implementación base | Construcción de operadores multi-qubit, Hamiltoniano de deriva \(H_d=\sum_i X_i\), Hamiltoniano de problema \(H_p\) (QUBO), ley de control y bucle principal de FALQON (`qubo_protocol`) |
| Costo computacional sin split | Análisis de complejidad \(\mathcal{O}(\text{steps}\cdot d^3)\) del enfoque directo (exponencial matricial densa por paso) |
| Aceleración con Strang split | Aprovecha que \(H_p\) es diagonal (evolución como fases) y que \(H_d\) es suma de Pauli-X (evolución como rotaciones \(R_x\) por qubit), evitando matrices densas |
| Comparación CPU: sin split vs. con split | Benchmark de precisión y tiempo de ejecución entre ambos métodos |
| Optimización bayesiana de hiperparámetros | Búsqueda automática de \(dt\), \(w\), \(T\) con Optuna, minimizando el *gap* energético respecto al mínimo exacto |
| Heurísticas (Random Kicks / Reference Perturbation) | Comparación con parámetros base fijos, evaluando energía final y probabilidad de éxito \(\phi\) |
| Optimización bayesiana por método | Búsqueda BEST-vs-BEST: cada variante (estándar, random kicks, reference perturbation) optimizada de forma independiente |
| Extensión a MaxCut | Reformulación del Hamiltoniano de problema para MaxCut y repetición del flujo de aceleración + optimización bayesiana |

## Resultados destacados

- **Validación física:** para el problema de partición (n=8), la energía mínima exacta obtenida por diagonalización es \(E_{\min}\approx -6889.0\), y se confirmó que \(H_p\) es estrictamente diagonal en la base computacional.
- **Speedup por Strang splitting:** con los mismos parámetros (\(dt=0.1\), 1000 pasos, \(w=1.3\)), el método con split entrega una precisión igual o levemente mejor que el método sin split, con un **speedup de ~362×** (de ~118 ms/paso a ~0.33 ms/paso).
- Este speedup es lo que habilita correr decenas/cientos de *trials* de optimización bayesiana en tiempos razonables.

## Tecnologías y librerías

- **Python**, `numpy`, `scipy.linalg` (exponenciación matricial y álgebra lineal)
- `matplotlib`, `pandas` (visualización y reporte de resultados)
- `optuna` (optimización bayesiana de hiperparámetros, sampler TPE)

## Estructura del enfoque técnico

- Representación del estado cuántico como vector denso de dimensión \(2^n\).
- Mapeo de variables binarias clásicas a operadores de Pauli-Z para construir el Hamiltoniano QUBO.
- Evolución temporal exacta vía `scipy.linalg.expm` (baseline) y evolución acelerada vía Strang splitting con aplicación eficiente de compuertas de 1 qubit (rotaciones \(R_x\)) usando reshape/transpose sobre el tensor de estado.
- Métricas de evaluación: energía final, *gap* respecto al mínimo exacto, error porcentual, tiempo total, tiempo por paso y *speedup*.

## Autor

Eduardo Andrés Novoa Carrasco — Ingeniero Civil Telemático (UTFSM), actualmente cursando Magíster en Ciencias de la Ingeniería mención Electrónica (UTFSM).

*Trabajo desarrollado a partir de una implementación base provista por el profesor Ariel Norambuena, extendida con optimización de rendimiento, ajuste automático de hiperparámetros y heurísticas de exploración.*
