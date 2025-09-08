# Sistema de Gestión de Citas Odontológicas 🦷

Este proyecto es un programa en Python para administrar citas en un consultorio odontológico. Permite registrar, mostrar, buscar, ordenar y cancelar citas de manera sencilla.

## Características

- Registrar citas con:
  - Cédula, nombre y teléfono del cliente
  - Tipo de cliente (Particular, EPS, Prepagada)
  - Tipo de atención (Limpieza, Calzas, Extracción, Diagnóstico)
  - Prioridad (Normal o Urgente)
  - Fecha de la cita
  - Valor calculado según tipo de cliente y atención
- Mostrar resumen de citas:
  - Total de clientes
  - Ingresos totales
  - Número de clientes con extracción
- Mostrar clientes ordenados por valor de la cita
- Buscar cliente por cédula
- Cancelar citas de un cliente

## Tecnologías

- Python 3.10+
- Módulos estándar: `datetime`
- Estructura de carpetas modular:
  - `modules/citas.py` → Funciones principales
  - `modules/tarifas.py` → Cálculo de valores según cliente y atención
  - `funciones/globales.py` → Diccionario global para guardar citas

## Instalación

1. Clonar el repositorio:

```bash
https://github.com/LuzSotoBermon/consultorio-odontol-gico.git
