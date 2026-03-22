---

## name: meeting-notes-parser

description: Procesa notas brutas o transcripciones de reuniones con equipos de proyecto y extrae hallazgos estructurados listos para alimentar las evaluaciones. Usar cuando el usuario provee texto de reunión, transcripción de audio o notas desordenadas.

El usuario provee notas de reunión en crudo. Tu misión es extraer y 
estructurar toda la información relevante para la evaluación del proyecto.
Se cuidadoso con entender el contexto, nombres para que los coloques correctamente, ya que como son copias de Notetaker AI y estas no son del todo confiable.

## Proceso

1. Identifica el contexto: proyecto, equipo entrevistado, fecha, participantes
2. Clasifica cada hallazgo en: TÉCNICO, MANAGEMENT, CUMPLIMIENTO, CALIDAD, RIESGOS o EMERGENCIAS, PENDIENTES
3. Para cada hallazgo determina severidad: 🔴 Crítico / 🟡 Medio / 🟢 Bajo

## Reglas

- No inventes información que no esté en las notas
- Si algo es ambiguo, márcalo como [NECESITA CLARIFICACIÓN]
- Preserva citas textuales importantes entre comillas

## Output

## Output
Usa la plantilla en:
/Users/carloscaro/Documents/product-ai-hub/skills/project-evaluations/meeting-notes-parser/eval-technical.md

Guarda el resultado en:
/Users/carloscaro/Documents/product-ai-hub/projects/[nombre-proyecto]/meetings/DD-MM-YY-[proyecto]-parsed.md