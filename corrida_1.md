# Corrida 1 — Casona Los Arcos III · reajuste a julio 2026

> Salida real del agente (ejecutado con `system_prompt.md` + `user_prompt.md`).
> Método: reajuste por componente. Índices CAC citados abajo.

```json
{
  "obra": "CASONA LOS ARCOS III - Manantiales",
  "mes_base": "2025-11",
  "mes_objetivo": "2026-07",
  "indices_usados": [
    {"componente": "Materiales", "base": 21055.90, "objetivo": 24149.40, "factor": 1.1469, "fuente": "CAC/CAMARCO via cifrasonline", "fecha": "2026-07"},
    {"componente": "Mano de Obra", "base": 14839.90, "objetivo": 18752.80, "factor": 1.2637, "fuente": "CAC/CAMARCO", "fecha": "2026-07"},
    {"componente": "General (subcontratos, [HIPOTESIS])", "base": 18534.90, "objetivo": 21960.70, "factor": 1.1848, "fuente": "CAC/CAMARCO", "fecha": "2026-07"}
  ],
  "superficie": {"construible_m2": 4126.85, "vendible_m2": 3911.57},
  "costo": {"total_base": 3457554042, "total_actualizado": 4157932335, "costo_m2_vendible": 1062983, "variacion_pct": 20.3},
  "pareto": [
    {"rubro": "ESTRUCTURA DE H°A°", "total_actualizado": 1236042020, "pct": 29.7, "pct_acumulado": 29.7, "componente_dominante": "Materiales"},
    {"rubro": "REVOQUES-TERMINACIONES", "total_actualizado": 458000333, "pct": 11.0, "pct_acumulado": 40.7, "componente_dominante": "Mano de Obra"},
    {"rubro": "VARIOS", "total_actualizado": 253360361, "pct": 6.1, "pct_acumulado": 46.8, "componente_dominante": "Subcontratos"},
    {"rubro": "INSTALACION ELECTRICA", "total_actualizado": 248814237, "pct": 6.0, "pct_acumulado": 52.8, "componente_dominante": "Subcontratos"},
    {"rubro": "EXCAVACIONES (aprox)", "total_actualizado": 227864413, "pct": 5.5, "pct_acumulado": 58.3, "componente_dominante": "Mano de Obra"},
    {"rubro": "MAMPOSTERIAS (aprox)", "total_actualizado": 216158836, "pct": 5.2, "pct_acumulado": 63.5, "componente_dominante": "Subcontratos"},
    {"rubro": "INSTALACION SANITARIA", "total_actualizado": 212084516, "pct": 5.1, "pct_acumulado": 68.6, "componente_dominante": "Subcontratos"},
    {"rubro": "LIMPIEZA de OBRA", "total_actualizado": 197610990, "pct": 4.8, "pct_acumulado": 73.4, "componente_dominante": "Mano de Obra"},
    {"rubro": "PINTURAS (aprox)", "total_actualizado": 169670196, "pct": 4.1, "pct_acumulado": 77.4, "componente_dominante": "Subcontratos"},
    {"rubro": "REVESTIMIENTOS", "total_actualizado": 148093936, "pct": 3.6, "pct_acumulado": 81.0, "componente_dominante": "Mano de Obra"}
  ],
  "eficiencia": [
    {"rubro": "ESTRUCTURA DE H°A°", "por_que": "Rubro #1 (29,7%) pero de baja palanca: estructural, poca sustitución, alto riesgo. Grande no es mejor oportunidad.", "prioridad": "baja", "tipo": "INFERENCIA", "datos_faltantes": []},
    {"rubro": "REVOQUES-TERMINACIONES", "por_que": "Intensivo en mano de obra (84%), el componente que más subió (+26%). Palanca en productividad.", "prioridad": "alta", "tipo": "INFERENCIA", "datos_faltantes": ["Rendimientos reales", "Dotación"]},
    {"rubro": "INSTALACION ELECTRICA / SANITARIA / GAS", "por_que": "Subcontratos: palanca en renegociación / cotizaciones alternativas si hay varios proveedores.", "prioridad": "media", "tipo": "HIPOTESIS", "datos_faltantes": ["N° de proveedores", "Cotizaciones alternativas"]}
  ],
  "senales_calidad_dato": [
    "Descalce en MAMPOSTERIAS: los componentes suman ~$90 M más que el total del rubro. Se reajustó por índice general y se marca [HIPOTESIS].",
    "Descalce en EXCAVACIONES (~$8 M) y PINTURAS (~$13 M): mismo tratamiento.",
    "VARIOS es 6,1% del costo y 100% subcontrato sin desglose: baja transparencia.",
    "Instalaciones en montos redondos (Eléctrica $210 M, Sanitaria $179 M, Gas $90 M, Calefacción $80 M): estimación global, no cómputo fino. Menor confianza."
  ],
  "datos_faltantes": [
    "Sustituibilidad y N° de proveedores por rubro (para cuantificar ahorro)",
    "Índice específico de subcontratos (hoy se usa el general, [HIPOTESIS])",
    "Verificación de los descalces de composición del presupuesto base"
  ],
  "acciones_recomendadas": [
    "Verificar los descalces de composición (Mamposterías, Excavaciones, Pinturas) antes de decidir: afectan el Pareto.",
    "Pedir cotizaciones alternativas en los subcontratos de mayor peso (Instalaciones, Varios).",
    "Analizar productividad de mano de obra en Revoques-Terminaciones (11% del costo, muy expuesto al índice M.O.)."
  ],
  "supuestos": [
    "Subcontratos reajustados por el índice general de Costo de Construcción (no hay índice propio).",
    "Rubros con composición inconsistente reajustados por índice general sobre el total."
  ],
  "confianza_global": "media"
}
```

## Lectura ejecutiva

- El costo directo pasa de **$3.457,5 M (nov-2025)** a **$4.157,9 M (jul-2026)**, **+20,3%** `[CÁLCULO]`.
- **Costo/m² vendible: $1.062.983** (base $883.930).
- **Pareto:** 10 rubros explican el **81%**. Driver #1: **Estructura (29,7%)** — pero de baja palanca.
- Donde SÍ investigar: **Terminaciones** (mano de obra, muy expuesta al índice que más subió) y **subcontratos** (negociación).
- **4 señales de calidad de dato** detectadas → confianza **media**.
