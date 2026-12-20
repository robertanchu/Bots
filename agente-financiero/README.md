# Agente financiero (revisión diaria de cartera)

Un agente que cada mañana revisa tu cartera de inversiones (Revolut,
MyInvestor u otros), consulta precios, mercado y noticias, y te manda una
notificación con el resumen y sus recomendaciones.

## Cómo funciona

```
Tarea programada de Claude (todos los días, 10:00 hora de Madrid)
   │
   ├── lee  agente-financiero/INSTRUCCIONES.md   (este repo: método y formato)
   ├── lee  Google Sheet privada: Perfil + Cartera
   ├── busca precios, macro y noticias en la web
   ├── escribe en la Sheet: Precios + Informes (con el JSON del panel)
   └── notificación con el informe completo
```

Panel visual: artifact "Mi cartera" en claude.ai, que lee en directo la
pestaña `Panel` de la hoja (vía Composio) y muestra cifras, gráficos,
opinión por inversión, plan de acción, noticias y el informe completo.

- **Sin servidores ni claves de API**: lo ejecuta una tarea programada de
  Claude Code en la nube.
- **Tus datos no están en este repo** (es público). La cartera vive en una
  Google Sheet privada de tu Drive.

## Mantenerlo al día

- Cuando compres o vendas, actualiza la pestaña `Cartera` de la hoja (o pide
  a Claude que lo haga pasándole el extracto del bróker).
- Ajusta tu perfil (horizonte, riesgo, asignación objetivo) en `Perfil`: el
  agente lo usa para juzgar si la cartera está desequilibrada.
- Para cambiar cómo analiza o el formato del informe, edita
  `INSTRUCCIONES.md`.

## Aviso

Es un análisis automatizado con fines informativos, no asesoramiento
financiero regulado. Las decisiones son tuyas.
