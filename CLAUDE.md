# McPato — reglas de categorización

Al importar transacciones nuevas desde Gmail (notificaciones BAC), aplicar estas reglas de categorización fijas antes de usar el criterio general:

- **COMOSA** (cualquier variante, ej. "COMOSA VEL") → categoría **Hogar** (icono 🏠).

## Metas de gasto (presupuesto nov 2026)

El dashboard compara el gasto de cada mes contra una meta total y una meta por rubro. La configuración está en `index.html`, constante `BUDGET` (junto a `SALARY`).

- Meta total = suma de los rubros: Q11,800 al mes. Metas: Super y hogar Q2,500, Gasolina o carga Q400, Restaurantes y café Q2,500, Salud, belleza y deporte Q1,800, Compras, suscripciones y regalos Q2,100, Viajes, transporte y otros Q2,500.
- La categoría **Hogar** (COMOSA, pago del apartamento) queda fuera de la meta porque es gasto fijo.
- Servicios e imprevistos (Q2,000) no pasan por tarjeta y no se miden.
- Una categoría nueva que no esté en ningún rubro cae en "Viajes, transporte y otros".
- Si se regenera `index.html`, conservar `BUDGET`, `renderGoals()` y la tarjeta `#goalCard`.
