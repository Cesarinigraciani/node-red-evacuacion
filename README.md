README.md

# Lógica de evacuación PCI – Node-RED

Este flujo simula la lógica de evacuación para un sistema PCI con centrales Cofem, aplicable a instalaciones tipo hotel u oficina. Incluye verificación manual, temporización, activación secuencial de grupos y pulsador de evacuación total.

## 🔁 Flujo incluido
- Detector óptico en Zona 1
- Temporizador de 30 segundos para verificación
- Activación de Grupo A (planta baja)
- Activación de Grupo B (evacuación total)
- Entrada por pulsador manual

## 🧠 Objetivo
Validar la lógica de evacuación antes de la revisión OCA, facilitando simulación y documentación técnica.

## 💡 Uso
Importar `logica_evacuacion.json` en Node-RED → Menú superior derecho → “Import” → Pegar JSON.

## ✨ Autor
César – Técnico líder en diseño de sistemas PCI, especializado en Cofem, automatización y documentación visual.
