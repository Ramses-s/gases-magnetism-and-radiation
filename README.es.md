# Gases, magnetismo y radiación térmica

[English](README.md) · **Español** · [Abrir el notebook](thermal_models.ipynb)

¿A qué temperatura alcanza un sistema magnético su mayor capacidad calorífica? En el modelo de espín 1, al duplicar el campo de 1 a 2, el máximo se desplaza de 0.52 a 1.06 en unidades reducidas. Su altura apenas cambia. Esto ocurre porque la curva depende del cociente entre campo y temperatura.

En esta tarea también calculé la entropía de un gas relativista clásico y el espectro de radiación térmica en dos dimensiones. Las seis gráficas provienen de modelos teóricos.

## Cómo cambia el espectro al aumentar la temperatura

![Espectro térmico en dos dimensiones a cuatro temperaturas](spectrum.png)

Al calentar el sistema, el máximo crece y se desplaza hacia longitudes de onda más cortas. Para medir el desplazamiento tomé el mayor valor de cada curva entre 0.2 y 5 μm.

| Temperatura (K) | Longitud de onda del máximo (μm) |
|---:|---:|
| 1500 | 2.446 |
| 2500 | 1.469 |
| 3500 | 1.049 |
| 5000 | 0.732 |

## Entropía del gas

Con una densidad de 10²⁵ partículas por metro cúbico y la masa del electrón, la entropía por partícula en unidades de la constante de Boltzmann aumenta de 7.99 a 38.37 entre 10⁴ y 10¹¹ K. Usé mpmath para evaluar las funciones de Bessel y NumPy para construir la malla de temperaturas.

## Ejecución local

```bash
python -m pip install -r requirements.txt
jupyter notebook thermal_models.ipynb
```
