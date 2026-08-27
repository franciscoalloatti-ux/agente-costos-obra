# Corrida 3 — Casona Los Arcos III · reajuste a julio 2026 (MÉTODO GENERAL)

> Salida real del agente. Mismo mes que la Corrida 1 (julio 2026) pero con **método de
> reajuste general** (un solo índice), en vez de por componente.
> Sirve para mostrar el impacto de la elección de método.

```json
{
  "obra": "CASONA LOS ARCOS III - Manantiales",
  "mes_base": "2025-11",
  "mes_objetivo": "2026-07",
  "metodo_reajuste": "general (un solo factor)",
  "indices_usados": [
    {"componente": "General (Costo Construcción)", "base": 18534.90, "objetivo": 21960.70, "factor": 1.1848, "fuente": "CAC/CAMARCO", "fecha": "2026-07"}
  ],
  "superficie": {"construible_m2": 4126.85, "vendible_m2": 3911.57},
  "costo": {"total_base": 3457554042, "total_actualizado": 4096612716, "costo_m2_vendible": 1047307, "variacion_pct": 18.5},
  "pareto": [
    {"rubro": "ESTRUCTURA DE H°A°", "total_actualizado": 1217766156, "pct": 29.7, "pct_acumulado": 29.7, "componente_dominante": "Materiales"},
    {"rubro": "REVOQUES-TERMINACIONES", "total_actualizado": 435735999, "pct": 10.6, "pct_acumulado": 40.4, "componente_dominante": "Mano de Obra"},
    {"rubro": "VARIOS", "total_actualizado": 253360361, "pct": 6.2, "pct_acumulado": 46.5, "componente_dominante": "Subcontratos"},
    {"rubro": "INSTALACION ELECTRICA", "total_actualizado": 248814237, "pct": 6.1, "pct_acumulado": 52.6, "componente_dominante": "Subcontratos"},
    {"rubro": "EXCAVACIONES", "total_actualizado": 227864413, "pct": 5.6, "pct_acumulado": 58.2, "componente_dominante": "Mano de Obra"},
    {"rubro": "MAMPOSTERIAS", "total_actualizado": 216158836, "pct": 5.3, "pct_acumulado": 63.5, "componente_dominante": "Subcontratos"}
  ],
  "senales_calidad_dato": [
    "Método general: NO reajusta por componente, así que no captura que la mano de obra subió más (+26%) que los materiales (+15%).",
    "VARIOS 6,2% y 100% subcontrato sin desglose.",
    "Instalaciones en montos redondos (estimación global)."
  ],
  "advertencia_metodo": "[INFERENCIA] El método general subestima el reajuste en obras intensivas en mano de obra: con un solo factor, el total queda por debajo del reajuste por componente. NO comparar este total con el de la Corrida 1 (por componente) sin aclarar el método.",
  "datos_faltantes": ["Sustituibilidad y N° de proveedores por rubro", "Índice específico de subcontratos"],
  "acciones_recomendadas": [
    "Preferir el reajuste por componente en obras con alta incidencia de mano de obra.",
    "Pedir cotizaciones alternativas en los subcontratos de mayor peso.",
    "Verificar los descalces de composición del presupuesto base."
  ],
  "supuestos": ["Reajuste con un único índice general de Costo de Construcción."],
  "confianza_global": "media"
}
```

## Lectura ejecutiva
- Con método general, el costo directo a julio 2026 da **$4.096,6 M (+18,5%)**; costo/m² **$1.047.307**.
- **Por componente (Corrida 1) daba $4.157,9 M (+20,3%).** La diferencia es de **$61,3 M**: el método general **subestima** porque no captura que la **mano de obra subió +26%** (vs materiales +15%).
- **Conclusión:** en una obra intensiva en mano de obra, reajustar por componente no es un lujo — el factor único borra ~1,5% del costo real.
