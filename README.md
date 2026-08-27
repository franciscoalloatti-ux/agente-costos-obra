# Analista de Estructura de Costos y Eficiencia de Obra

> **Demo en vivo:** https://ephemeral-truffle-f54b69.netlify.app/
>
> Agente (contrato de prompt) que reajusta el presupuesto de una obra por índice CAC, arma
> el Pareto de costos y señala dónde investigar eficiencias — sin inventar datos.
> Caso real: **Casona Los Arcos III — Manantiales** (Córdoba).

## Qué construí

Un **contrato de agente** (system prompt + user prompt) para una tarea recurrente de un
desarrollador inmobiliario: tomar el presupuesto de costo directo de una obra a un mes base,
**actualizarlo con índices CAC**, mostrar **dónde se concentra el costo (Pareto)** y marcar
**dónde tiene sentido investigar eficiencias** — con una disciplina fuerte de honestidad
(distingue dato / cálculo / inferencia / hipótesis, declara faltantes, no inventa ahorros ni
confunde precio − costo con rentabilidad).

Lo graduable es el contrato: `system_prompt.md` + `user_prompt.md` + las tres corridas.
Además hay una **vista web** (`plataforma.html`) que ejecuta las mismas reglas sobre los
datos reales para *ver* al agente en acción.

## Cómo se lo pedí

Trabajé con un agente (Claude) **por etapas**, pidiéndole explícitamente que fuera crítico y
no me complaciera. Los pasos principales:

1. **Diagnóstico crítico de la idea.** Mi idea original —"agente semanal de inteligencia
   inmobiliaria" que juntaba costos + precios de mercado + Pareto + finanzas— era demasiado
   amplia. El agente la marcó como *"un sistema de 3–4 agentes disfrazado de uno"* y me hizo
   angostarla.
2. **Definir el MVP:** costos + Pareto + reajuste, dejando mercado y finanzas como
   extensiones que degradan a "dato faltante".
3. **Arquitectura:** inputs fijos (→ system) vs variables (→ user), procesamiento,
   validaciones.
4. **System prompt** (identidad estable, reglas anti-alucinación, metodología, formato).
5. **User prompt** con datos reales (presupuesto del Casona + índices CAC + parámetros).
6. **Corrida 1 real** y análisis de la salida → **iteración**.

La regla que respeté todo el tiempo: *"no escribas un prompt perfecto; especificá, probá con
un caso real, observá qué falla, cambiá una sola pieza y comprobá si mejoró."*

## Qué funciona

Corrida 1 **ejecutada con datos reales** (reajuste nov-2025 → jul-2026, índices CAC):

- Costo directo: **$3.457,5 M (base)** → **$4.157,9 M (jul-2026)**, variación **+20,3%**.
- **Costo / m² vendible:** $883.930 → **$1.062.983**.
- **Pareto:** 10 de 20 rubros explican el **81%** del costo. Driver #1: **Estructura H°A°
  (29,7%)**.
- **Reajuste por componente:** Materiales ×1,147 · Mano de Obra ×1,264 · Subcontratos ×1,185
  (índice general, declarado como [HIPÓTESIS]).
- **Detección automática de descalces** en el presupuesto base (Excavaciones, Mamposterías,
  Pinturas), donde la composición Mat+MO+Sub no cierra con el total del rubro.
- **Salida estructurada (JSON)** con el mismo esquema en cada corrida → comparable.
- La **plataforma** (`plataforma.html`) permite: elegir el **mes** (dic-25 → jul-26, con
  tabla de **evolución mensual** para ver cómo estaba cada mes), alternar el **método de
  reajuste** (por componente vs índice general), y cargar el **benchmark del Colegio de
  Arquitectos** ($/m² casa tipo por mes) mostrando la comparación **con la advertencia de
  que no es directamente comparable** con una obra multifamiliar.

## Qué falta o qué falló

- **Iteración 2 pendiente de completar** con la Corrida 3 (ver abajo el andamiaje).
- **Mercado y análisis financiero** (VAN/TIR) quedaron como extensiones, no en el MVP.
- Los **descalces** son del Excel base: el agente los marca, pero no los corrige.
- **Sin feed automático:** el presupuesto y los índices se cargan a mano (los índices
  posteriores al corte del modelo deben venir en el input, con fuente y fecha).
- La priorización de eficiencia **no cuantifica el ahorro** (a propósito): lo pide, no lo
  inventa.

## Las tres corridas (resumen comparativo)

| Corrida | Mes objetivo | Método | Total actualizado | $/m² vend. | Variación |
|---|---|---|--:|--:|--:|
| **1** (`corrida_1.md`) | julio 2026 | por componente | $4.157,9 M | $1.062.983 | +20,3% |
| **2** (`corrida_2.md`) | marzo 2026 | por componente | $3.707,9 M | $947.920 | +7,2% |
| **3** (`corrida_3.md`) | julio 2026 | **general** | $4.096,6 M | $1.047.307 | +18,5% |

Lo que muestran, comparadas:
- **1 vs 2** (mismo método, distinto mes): la **estructura del Pareto no cambia** (Estructura
  ~29,7%, mismos drivers); lo que cambia es el **nivel** por inflación. La salida es
  comparable entre corridas — que es lo que se buscaba.
- **1 vs 3** (mismo mes, distinto método): el método **general subestima $61,3 M (~1,5%)**
  frente al reajuste por componente, porque no captura que la **mano de obra subió +26%** vs
  materiales +15%. Argumento concreto de por qué separar componentes importa.

> Las corridas se ejecutaron con el contrato que ya incluye la Iteración 1 (reconciliación).
> La Iteración 2 (origen del dato) se detectó observándolas.

### Roadmap / próximos pasos (con su límite honesto)
- **Índice CAC automático cada mes:** el agente, con búsqueda web, obtiene el **Indicador
  CAMARCO** oficial (camarco.org.ar) y lo cita — así verificamos la serie. Para que corra
  **solo cada mes** hace falta un agente programado; una página estática no puede por CORS.
  Regla: no mezclar CAC/CAMARCO con INDEC ICC (dan % distintos).
- **Resumen diario de contexto de mercado (Córdoba):** el agente junta y resume noticias de
  fuentes confiables (CEDUC, La Voz, InfoNegocios, Proyectar Córdoba), **citando**. Solo es
  honesto con fuentes reales; si no hay nada, dice "sin novedades". Para que sea diario y
  solo, necesita un runner programado.
- **Reportes por email con alertas:** el agente ya redacta el reporte y detecta lo que
  falta; **enviarlo solo** = agente programado + integración de email (no envía por su
  cuenta).
- **Análisis financiero (VAN/TIR):** solo con datos reales (terreno, m², precio, plazo,
  tasa); nunca inventa variables faltantes.
- **Integración con el Excel maestro de presupuestos** para no cargar rubros a mano.

## Las dos iteraciones

### Iteración 1 — regla de reconciliación (pieza: Restricciones/Metodología del system) ✅

- **Problema observado:** al correr la Corrida 1, el rubro *Mamposterías* aparece reajustado
  a **$327,6 M** y sube al **puesto #3 del Pareto**, cuando su total base es **$182,4 M**
  (×1,18 ≈ $216 M).
- **Evidencia textual:** `MAMPOSTERIAS  base=182.438.739  v1=327.604.225 (#3)`.
- **Causa:** en el presupuesto, Materiales+MO+Subcontratos de ese rubro suman **$90 M más**
  que el total; el contrato v1 reajustaba "por componente" sin verificar la reconciliación.
- **Pieza modificada (una sola):** METODOLOGÍA → Reajuste por componente. Se agregó:
  > "Antes de reajustar, verificá que Materiales+MO+Subcontratos = total del rubro (±1%). Si
  > NO reconcilia, aplicá el índice general al total, marcalo como [HIPÓTESIS/aprox] y listá
  > el descalce en `senales_calidad_dato`."
- **Después (v2):** Mamposterías vuelve a **$216,2 M** y cae al **#6**; el total global baja
  **$92,3 M (−2,2%)**; y aparece el descalce de $90 M como señal.
- **Qué aprendí:** una validación ausente distorsiona la conclusión principal (dónde está la
  plata) *aunque el cálculo funcione*. El contrato debe obligar a chequear la consistencia
  del **input**, no solo a computar.

### Iteración 2 — distinguir dato computado de estimación global (pieza: FORMATO) ✅

- **Problema observado:** en las corridas, las instalaciones entran con **montos redondos**
  (Eléctrica $210 M, Sanitaria $179 M, Gas $90 M, Calefacción $80 M) — son estimaciones
  globales, no cómputo fino — pero aparecen en el Pareto con la misma jerarquía y confianza
  que un rubro computado. Inst. Eléctrica queda **#4**, por encima de rubros computados.
- **Evidencia textual:** `INSTALACION ELECTRICA base=210.000.000 (redondo) → #4 del Pareto`,
  indistinguible de Estructura ($1.028 M, computada rubro por rubro).
- **Pieza modificada (una sola, distinta de la Iteración 1):** FORMATO. Se agregó al esquema
  de salida un campo por rubro `"origen_dato": "computado | estimacion_global"` y la regla:
  *"marcá como [estimación global] los rubros con monto redondo/global y bajales la
  confianza; no bases una decisión en ellos sin pedir cómputo o cotización."*
- **Antes:** todos los rubros con la misma confianza aparente.
- **Después:** las 4 instalaciones quedan etiquetadas [estimación global]; se agrega la
  acción "pedir cómputo/cotización de instalaciones antes de decidir sobre esos montos".
- **Qué aprendí:** la confianza no es uniforme entre rubros. El formato tiene que **exponer
  el origen del dato** para no tratar una estimación gruesa como si fuera un cómputo fino.

## Qué aprendí

- La diferencia entre un prompt y un **contrato**: el valor está en las **restricciones y las
  validaciones**, no en la redacción linda.
- **System vs user:** poner lo estable en el system y lo variable en el user hace el agente
  reutilizable y las corridas comparables.
- **Iterar de a una pieza** permite atribuir la mejora al cambio: si toco dos cosas, no sé
  cuál funcionó.
- La honestidad metodológica (etiquetar dato/cálculo/inferencia/hipótesis, declarar
  faltantes, no inventar ahorros) **mejora** la utilidad, no la limita.

---

## Archivos

| Archivo | Qué es |
|---|---|
| `system_prompt.md` | El contrato (identidad estable + reglas + formato). |
| `user_prompt.md` | El pedido puntual con los datos reales del Casona (Corrida 1). |
| `corrida_1.md` / `corrida_2.md` / `corrida_3.md` | Las tres salidas del agente (jul componente · mar componente · jul general). |
| `plataforma.html` | Vista web del agente sobre los datos reales. |
| `COMO_CORRER_E_ITERAR.md` | Instructivo para correr las corridas e iterar. |
| `README.md` | Este archivo. |
