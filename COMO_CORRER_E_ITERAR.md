# Cómo correr el agente y hacer las iteraciones (vos mismo)

Esta plataforma es un **contrato de prompt**: no se instala nada. Se corre pegando dos
textos en Claude (o ChatGPT) y observando la salida real.

## 1. Cómo correr una corrida
1. Abrí Claude/ChatGPT, en un chat nuevo.
2. Pegá **todo** el contenido de `system_prompt.md` como primer mensaje (es el contrato).
3. Pegá el contenido de `user_prompt.md` como segundo mensaje (es el pedido + los datos).
4. Guardá la salida (JSON + render) en `corrida_1.md`.

## 2. Las tres corridas (casos reales, mismo contrato)
Corré el mismo `system_prompt.md` y cambiá solo el `user_prompt.md`:

- **Corrida 1 — reajuste a julio 2026** (el `user_prompt.md` tal cual). Caso base.
- **Corrida 2 — reajuste a marzo 2026.** En el user prompt, cambiá "mes objetivo" a
  marzo 2026 y usá estos índices CAC reales:
  | Componente | nov-2025 | mar-2026 |
  |---|--:|--:|
  | Materiales | 21.055,90 | 22.204,20 |
  | Mano de Obra | 14.839,90 | 16.205,20 |
  | General | 18.534,90 | 19.771,20 |
  Sirve para ver que la salida es **comparable entre corridas** (mismo formato, otro mes).
- **Corrida 3 — julio 2026 con restricción.** Agregá en "Restricciones de esta corrida":
  *"No puedo intervenir el rubro Estructura (ya contratado)."* Así forzás el criterio
  **"el rubro más grande NO es la mejor oportunidad"**: el agente tiene que mirar dónde SÍ
  hay palanca (terminaciones, instalaciones por subcontrato, etc.).

## 3. Cómo iterar (la parte que más puntúa — 30%)
Regla de oro de la materia: **modificá UNA SOLA pieza del contrato por vez**, para poder
atribuir la mejora al cambio. El ciclo es:

1. Corré y **leé la salida real**.
2. Encontrá una **falla concreta** (textual, no "quedó raro"): un número mal, una
   conclusión indebida, un dato inventado, algo que faltó marcar.
3. Identificá **cuál de las 6 piezas** la causa (rol / contexto / tarea / restricciones /
   formato / ejemplos).
4. Modificá **solo esa pieza** en `system_prompt.md` (o en el user prompt si es la tarea).
5. **Volvé a correr el mismo caso** y compará antes/después.
6. Documentá: problema · evidencia textual · pieza modificada · versión anterior · cambio ·
   versión nueva · diferencia observable · qué aprendiste.

## 4. Ejemplo real de iteración (así se detectó la Iteración 1)

> Nota: el `system_prompt.md` entregado **ya incluye** esta mejora (y la de la Iteración 2).
> Este ejemplo muestra cómo se detectó. Para reproducir el "antes", quitá temporalmente la
> regla de reconciliación del contrato.

**Problema observado:** al correr la Corrida 1, el rubro *Mamposterías* aparece reajustado
a **$327,6 M** y sube al **puesto #3 del Pareto**, cuando su total base es **$182,4 M**
(×1,18 debería dar ~$216 M).
**Causa:** en el presupuesto, Materiales+MO+Subcontratos de ese rubro suman **$90 M más**
que el total del rubro (inconsistencia del Excel). El contrato v1 reajusta "por componente"
sin verificar que la composición cierre con el total.
**Pieza modificada:** *Restricciones/Validaciones* del system prompt (una sola).
**Cambio a agregar** (pegar dentro de la sección METODOLOGÍA → Reajuste por componente):
> "Antes de reajustar, verificá que Materiales+MO+Subcontratos = total del rubro (±1%).
> Si NO reconcilia, no reajustes por componente: aplicá el índice general al total,
> marcalo como [HIPÓTESIS/aprox] y listá el descalce en `senales_calidad_dato`."

**Después (v2):** Mamposterías vuelve a **$216,2 M** y cae al **puesto #6**; el total global
baja **$92,3 M**; y aparece el descalce de $90 M como señal de calidad de dato.
**Aprendizaje:** una validación ausente distorsiona la conclusión principal (dónde está la
plata) aunque el cálculo "funcione". El contrato debe obligar a chequear la consistencia
del input, no solo a computar.

> Para la **Iteración 2**, corré la Corrida 3 (con la restricción) y fijate si el agente
> igual "empuja" a mirar el rubro más grande, o si la sección de eficiencia inventa un
> ahorro sin datos. Ahí vas a tener tu segunda falla real para arreglar (una sola pieza).

## 5. Qué se entrega (formato de la materia)
En una carpeta del repo: `system_prompt.md`, `user_prompt.md`, `corrida_1.md`,
`corrida_2.md`, `corrida_3.md` y `README.md` (formato estándar, contando las DOS
iteraciones). Rúbrica: especificación 30 · iteraciones 30 · output estructurado y
repetible 25 · reflexión 15.
