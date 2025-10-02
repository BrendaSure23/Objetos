# 🏦 Sistema Bancario: Versión con Abstracción

---

## Principio Clave: El Contrato y la Implementación

El objetivo de este diseño es obligar a las clases hijas a definir su propia lógica para depositar y extraer, garantizando que todos los tipos de cuenta (ahorro, corriente, etc.) tengan esas funcionalidades.

### Clase Base: `CuentaBancaria`
* **Es una clase abstracta:** Utiliza `from abc import ABC, abstractmethod` y hereda de `ABC`.
* **Métodos Abstractos:** Los métodos `depositar()` y `extraer()` se definen como abstractos (con `@abstractmethod`) y su cuerpo contiene solo **`pass`**.
* **Consecuencia:** La clase `CuentaBancaria` por sí sola no puede ser instanciada.

### Clases Hijas: `CuentaAhorro` y `CuentaCorriente`
* **Repetición de Código:** Dado que los métodos del padre están vacíos (`pass`), la clase hija debe **escribir toda la lógica** desde cero: validar el monto, actualizar el saldo, e imprimir los mensajes.
* **Desventaja:** Como se mencionó, esto genera **duplicación de código** (por ejemplo, la lógica de `if monto > 0: self._saldo += monto` se debe repetir en `CuentaAhorro` y `CuentaCorriente`).

### Ventaja
La principal ventaja es la **imposición de estructura**. Si mañana se crea una nueva cuenta, Python forzará al desarrollador a implementar `depositar()` y `extraer()`, haciendo el diseño a prueba de olvidos.
