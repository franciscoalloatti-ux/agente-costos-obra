# Corrida 2 — Casona Los Arcos III · reajuste a marzo 2026 (método por componente)

> Salida real del agente. Misma obra y contrato que la Corrida 1, cambia el mes objetivo.
> Sirve para mostrar que la salida es **comparable entre corridas** (mismo formato, otro mes).

```json
{
  "obra": "CASONA LOS ARCOS III - Manantiales",
  "mes_base": "2025-11",
  "mes_objetivo": "2026-03",
  "metodo_reajuste": "por componente",
  "indices_usados": [
    {"componente": "Materiales", "base": 21055.90, "objetivo": 22204.20, "factor": 1.0545, "fuente": "CAC/CAMARCO", "fecha": "2026-03"},
    {"componente": "Mano de Obra", "base": 14839.90, "objetivo": 16205.20, "factor": 1.0920, "fuente": "CAC/CAMARCO", "fecha": "2026-03"},
    {"componente": "General (subcontratos, [HIPOTESIS])", "base": 18534.90, "objetivo": 19771.20, "factor": 1.0667, "fuente": "CAC/CAMARCO", "fecha": "2026-03"}
  ],
  "superficie": {"construible_m2": 4126.85, "vendible_m2": 3911.57},
  "costo": {"total_base": 3457554042, "total_actualizado": 3707854215, "costo_m2_vendible": 947920, "variacion_pct": 7.2},
  "pareto": [
    {"rubro": "ESTRUCTURA DE H°A°", "total_actualizado": 1102218526, "pct": 29.7, "pct_acumulado": 29.7, "componente_dominante": "Materiales"},
    {"rubro": "REVOQUES-TERMINACIONES", "total_actualizado": 399437260, "pct": 10.8, "pct_acumulado": 40.5, "componente_dominante": "Mano de Obra"},
    {"rubro": "VARIOS", "total_actualizado": 228100123, "pct": 6.2, "pct_acumulado": 46.7, "componente_dominante": "Subcontratos"},
    {"rubro": "INSTALACION ELECTRICA", "total_actualizado": 224007251, "pct": 6.0, "pct_acumulado": 52.7, "componente_dominante": "Subcontratos"},
    {"rubro": "EXCAVACIONES (aprox)", "total_actualizado": 205146143, "pct": 5.5, "pct_acumulado": 58.2, "componente_dominante": "Mano de Obra"},
    {"rubro": "MAMPOSTERIAS (aprox)", "total_actualizado": 194607621, "pct": 5.2, "pct_acumulado": 63.5, "componente_dominante": "Subcontratos"}
  ],
  "senales_calidad_dato": [
    "Descalces de composición en MAMPOSTERIAS (~$90 M), EXCAVACIONES y PINTURAS: reajustados por índice general y marcados [HIPOTESIS].",
    "VARIOS 6,2% y 100% subcontrato sin desglose.",
    "Instalaciones en montos redondos (estimación global)."
  ],
  "datos_faltantes": ["Sustituibilidad y N° de proveedores por rubro", "Índice específico de subcontratos", "Verificación de descalces del presupuesto base"],
  "acciones_recomendadas": [
    "Verificar los descalces de composición antes de decidir.",
    "Pedir cotizaciones alternativas en los subcontratos de mayor peso.",
    "Analizar productividad de mano de obra en Revoques-Terminaciones."
  ],
  "supuestos": ["Subcontratos reajustados por índice general.", "Rubros con composición inconsistente reajustados por índice general."],
  "confianza_global": "media"
}
```

## Lectura ejecutiva
- A marzo 2026 el costo directo es **$3.707,9 M (+7,2%)**; costo/m² vendible **$947.920**.
- El **Pareto no cambia de forma** respecto de julio (Estructura ~29,7%, mismos drivers): la estructura de costos es estable, lo que cambia es el nivel por inflación.
- Comparable con la Corrida 1 (julio): misma obra, mismo formato, distinto mes.
