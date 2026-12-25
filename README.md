# Road to Maratón

Plan y seguimiento para la **Maratón Elche-Alicante** (28 de noviembre de 2027, fecha provisional), con la **media Rock 'n' Roll Madrid** (25 de abril de 2027) como ensayo.

- 47 semanas, del lunes 4 de enero al domingo 28 de noviembre de 2027
- 1.867 km previstos, con semanas de carga, descarga y carrera
- Semana tipo: lunes y jueves gimnasio + carrera corta, martes rodaje, miércoles calidad, viernes y sábado descanso, domingo tirada larga

## Qué hay aquí

| Fichero | Qué es |
| --- | --- |
| `index.html` | Página interactiva: plan y progreso, km y notas por semana, ritmos, calculadora y carreras de Strava |
| `data/plan.json` | Copia del plan (semanas, ritmos objetivo, semana tipo) |

La fuente de verdad es la hoja de Claude **“Planning maratón noviembre 2027”**. `data/plan.json` es una copia para que la página funcione fuera de Claude (por ejemplo en GitHub Pages).

Web: https://gonfa1999.github.io/RoadToMaraton

## Cómo funciona la página

| Función | Abierta en claude.ai | En GitHub Pages / local |
| --- | --- | --- |
| Plan y progreso | Lee la hoja en directo | Usa `data/plan.json` |
| Apuntar km y notas | Se guardan en la página (base de datos del artefacto) | Solo lectura |
| Calculadora de ritmos | Sí | Sí |
| Sesión a sesión y ritmo por carrera | Compara el plan con tus carreras de Strava | Solo muestra lo previsto |
| Strava | Lee tus carreras con tu conector (solo lectura) | No disponible |

Los km hechos se muestran por prioridad: hoja → apuntados en la página → suma de Strava.

## Verla en local

```bash
python3 -m http.server 8000
# abre http://localhost:8000
```

Para publicarla en GitHub Pages: *Settings → Pages → Deploy from a branch → main / (root)*.

## Actualizar la copia del plan

Si cambias la hoja, actualiza `data/plan.json` (o pídeselo a Claude) y haz commit.
