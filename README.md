# PhysicalPicking

¿Qué deporte se ajusta mejor a tu condición física? PhysicalPicking reúne pruebas físicas, medidas corporales y cuestionarios, construye un perfil y lo compara con lo que exigen 14 familias deportivas.

Es el proyecto de grado de Ingeniería de Software de la Universidad de Cundinamarca, postulado a mención meritoria.

[Ver demo](https://physicalpickingfront.onrender.com) (se puede entrar como invitado y cargar datos de ejemplo con **Rellenar demo**)

![Resultado de una evaluación: cuerpo en 3D con las brechas por capacidad y compatibilidad con cada deporte](docs/vista.jpg)

> Es un prototipo académico para adultos de 18 a 30 años. Los resultados son orientativos y no reemplazan la valoración de un profesional.

## Qué hace

- Guía la evaluación paso a paso, con el filtro de seguridad PAR-Q+ antes de las pruebas físicas.
- Evalúa cinco capacidades: fuerza prensil, fuerza explosiva, resistencia aeróbica, flexibilidad y equilibrio.
- Incluye cuestionarios de actividad física (IPAQ), sueño (PSQI), motivación (BREQ-3) y barreras (BBAQ-21).
- Muestra en un cuerpo 3D qué capacidades cumplen y cuáles tienen brecha frente a cada deporte.
- Genera informes en PDF, guarda el historial y tiene un asistente con inteligencia artificial.

## Cómo está organizado

La lógica de evaluación está separada de la interfaz, en funciones puras que se prueban sin navegador.

| Carpeta | Contenido |
| :--- | :--- |
| `src/evaluacion/` | Validación, baremos, perfil funcional, motor de decisión y ranking |
| `src/components/` | Pantallas, asistente paso a paso y visualización 3D |
| `test/` | Pruebas automatizadas |
| `docs/` | [Arquitectura del flujo](docs/ARQUITECTURA_EVALUACION.md) y [fundamento del baremo de resistencia](docs/FUNDAMENTO_BAREMO_RESISTENCIA.md) |

La API que cifra y guarda los datos está en [PhysicalPicking](https://github.com/Colibri33/PhysicalPicking).

## Tecnologías

React 18, Vite, Three.js, Supabase y jsPDF.

## Ejecutarlo

Crea un archivo `.env` con los datos de tu proyecto de Supabase:

```bash
VITE_SUPABASE_URL=https://tu-proyecto.supabase.co
VITE_SUPABASE_ANON_KEY=tu-clave-publica
VITE_API_URL=http://localhost:8080
```

```bash
npm install
npm run dev
npm test
```
