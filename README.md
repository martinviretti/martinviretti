## Hola, soy Martín Viretti

Trabajo en **GRC de seguridad de la información** (gobierno, riesgo y cumplimiento) en banca, desde la segunda línea: definimos el criterio de los controles de seguridad, los evaluamos y hacemos su seguimiento, incluidos los de los proveedores. Mi especialidad es el cruce con la **IA**: usarla para hacer el trabajo de GRC más rápido y trazable (evaluar proveedores, ordenar controles y evidencia, investigar con fuentes verificables) y ayudar a que las organizaciones la adopten con buen gobierno y criterio sobre los datos.

Para eso construyo herramientas propias con IA generativa: agentes, RAG, voz a texto local y automatización con Claude Code.

Buenos Aires, Argentina.

### Proyectos destacados

| Proyecto | Qué es | Tecnología |
|---|---|---|
| [**research-standard**](https://github.com/martinviretti/research-standard) | Research con varios agentes para Claude Code: entrevista para encuadrar, búsqueda en paralelo, verificación de cada dato contra su fuente e informe `.docx` con todas las citas. | Claude Code, agentes, Python |
| [**susurro**](https://github.com/martinviretti/susurro) | Copiloto de reuniones para Windows: transcribe en local, detecta preguntas y prepara puntos de apoyo con tus documentos. El audio nunca sale de la PC. | Whisper + OpenVINO (NPU), RAG con BM25, PySide6, Claude |
| [**latido**](https://github.com/martinviretti/latido) | Tareas con reloj al costado de la pantalla, manejo por voz, plan del día con IA y detector de enfoque que nunca lee el contenido de la pantalla. | Python, Whisper local, extensión de navegador, varios proveedores de IA |
| [**claude-prompt-tuner**](https://github.com/martinviretti/claude-prompt-tuner) | Mejora tus prompts con Ctrl+Space dentro de la app de Claude: muestra qué entendió, propone una versión y pregunta lo que falta. | Python, pywebview, Claude Code CLI |
| [**plaza-san-fernando**](https://github.com/martinviretti/plaza-san-fernando) | Una plaza real de San Fernando en 3D en el navegador, con tránsito y personajes. Se mejora en ciclos con agentes que comparan la escena con fotos reales. | Three.js, OpenStreetMap, agentes de QA |

### Cómo trabajo

- **Privacidad primero:** proceso local cuando se puede (voz, documentos) y datos personales fuera del repositorio.
- **Verificable:** cada proyecto tiene pruebas, y en research cada afirmación se rastrea hasta su fuente, como la evidencia de un control.
- **Documentado:** diagramas de arquitectura y READMEs pensados para que otro lo entienda y lo use.
