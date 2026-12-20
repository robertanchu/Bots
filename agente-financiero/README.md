# Agente financiero (revisión diaria de cartera)

Un agente que cada mañana revisa tu cartera de inversiones (Revolut,
MyInvestor u otros), consulta precios, mercado y noticias, y te manda una
notificación con el resumen y sus recomendaciones.

## Cómo funciona

```
Tarea programada de Claude (de lunes a viernes, 09:00 hora de Madrid)
   │
   ├── lee  agente-financiero/INSTRUCCIONES.md   (este repo: método y formato)
   ├── lee  correos de confirmación de MyInvestor → Movimientos → Cartera
   ├── lee  Google Sheet privada: Perfil + Cartera
   ├── busca precios, macro y noticias en la web
   ├── escribe en la Sheet: Precios + Informes (con el JSON del panel)
   └── notificación corta (5-7 líneas); el informe completo, en el panel
```

Auditor independiente (`AUDITOR.md`): otra tarea programada, los domingos a
las 11:00, que revisa lo que ha hecho el agente diario en la semana
(exactitud de datos, cumplimiento de reglas, historial de aciertos de sus
recomendaciones) y propone mejoras. Solo escribe en las pestañas
`Auditoría` y `Seguimiento`; nunca cambia la cartera ni las instrucciones.
Las propuestas se aplican solo si el usuario las acepta.

Panel visual: artifact "Mi cartera" en claude.ai, que lee en directo la
pestaña `Panel` de la hoja (vía Composio) y muestra cifras, gráficos,
opinión por inversión, plan de acción, noticias y el informe completo.

- **Sin servidores ni claves de API**: lo ejecuta una tarea programada de
  Claude Code en la nube.
- **Tus datos no están en este repo** (es público). La cartera vive en una
  Google Sheet privada de tu Drive.

## Mantenerlo al día

- **MyInvestor**: nada que hacer. Cada mañana el agente lee los correos de
  confirmación de operación, los apunta en `Movimientos` y actualiza
  `Cartera` (participaciones, coste y precio medio).
- **Revolut** (no manda confirmaciones): escribe la operación en una fila de
  `Movimientos` con Estado `Pendiente`, o díselo a Claude en un chat. El
  agente la aplica en el siguiente informe.
- Ajusta tu perfil (horizonte, riesgo, asignación objetivo) en `Perfil`: el
  agente lo usa para juzgar si la cartera está desequilibrada.
- Para cambiar cómo analiza o el formato del informe, edita
  `INSTRUCCIONES.md`.

## Aviso

Es un análisis automatizado con fines informativos, no asesoramiento
financiero regulado. Las decisiones son tuyas.
