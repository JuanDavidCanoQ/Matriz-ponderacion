# Matriz de Ponderación · Weighted Decision Matrix

**Español** · [English](#english)

Herramienta web para evaluar y priorizar opciones con criterios ponderados.

**En línea:** https://matriz-ponderacion.vercel.app

![Matriz de ponderación en un portátil y un teléfono](imagenes/app/lamina-oscuro-es.webp)

## Qué hace
- Criterios y pesos editables, con redistribución automática de los pesos.
- Puntaje y ranking en vivo, con conclusiones generadas automáticamente.
- Prueba de robustez: punto de quiebre exacto de cada peso y 2.000 simulaciones; el resultado sale como robusto, sensible o frágil.
- Escenarios predefinidos para empezar rápido.
- Exporta a PNG y Excel; disponible en español e inglés.

## Cómo está hecho
`index.html` presenta la herramienta y `app/index.html` es la aplicación: HTML, CSS y JavaScript, sin frameworks. Para usarla en local basta con abrir `app/index.html` en el navegador.

## Licencia
MIT (ver `LICENSE`). Autor: Juan David Cano · [Portafolio](https://jdc-portafolio.vercel.app)

---

## English

A web tool to evaluate and prioritize options using weighted criteria.

**Live:** https://matriz-ponderacion.vercel.app

### What it does
- Editable criteria and weights, with automatic weight redistribution.
- Live scoring and ranking, with automatically generated conclusions.
- Robustness check: exact break-even point of each weight plus 2,000 simulations; the result is labeled robust, sensitive or fragile.
- Preset scenarios for a quick start.
- PNG and Excel export; available in Spanish and English.

### How it's built
`index.html` introduces the tool and `app/index.html` is the app: HTML, CSS and JavaScript, no frameworks. To run it locally, just open `app/index.html` in a browser.

### License
MIT (see `LICENSE`). Author: Juan David Cano · [Portfolio](https://jdc-portafolio.vercel.app)
