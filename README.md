# Simulador de máquinas térmicas y ciclo de Carnot

Simulador web interactivo para **Tecnología e Ingeniería · 2.º Bachillerato** (tema de máquinas térmicas).

**Web:** https://alexcodepy.github.io/simulador-maquinas-termicas/

## Qué hace

- **Elige la máquina:** motor térmico, máquina frigorífica o bomba de calor (caso de invierno, calefacción, o de verano, aire acondicionado).
- **Dos modos:** sin números se ve solo el funcionamiento; con el **modo números** aparecen los datos y todos los cálculos.
- **Datos del problema (modo números):** rellenas lo que conozcas (Tc, Tf, η o COP, Qc, W, Qf, ciclos/s, potencia) y el simulador calcula el resto. Azul = tus datos, naranja = calculado, rojo = incompatible.
- **Diagrama p‑V del ciclo de Carnot** con punto arrastrable, imán en los vértices 1‑4 y animación (barra espaciadora para animar/pausar). Vista ajustada como la del libro o vistas reales a escala (lineal y logarítmica).
- **Qué ocurre en cada fase**, con un **pistón animado** que sube y baja, signos de Q, W y ΔU, y las fórmulas con los números sustituidos.
- **Diagrama de la máquina** (foco caliente, máquina, foco frío) con flechas proporcionales a la energía.
- **Cálculos paso a paso** en el orden en que se resuelve tu problema, rendimiento ideal (η de Carnot o COP), tablas de estados y balance por fases.
- Ejemplos reales (central térmica supercrítica, bomba de calor aerotermia, frigorífico).

## Modelo

Ciclo de Carnot reversible con gas ideal: dos isotermas (p·V = cte) y dos adiabáticas (T·V^(γ−1) = cte).

- Motor: η = 1 − Tf/Tc = W/Qc
- Frigorífica: COP = Tf/(Tc − Tf) = Qf/W
- Bomba de calor: COP = Tc/(Tc − Tf) = Qc/W
- Balance: Qc = W + Qf; potencia P = W·f

Página única (`index.html`) sin dependencias, solo HTML, CSS y JavaScript.
