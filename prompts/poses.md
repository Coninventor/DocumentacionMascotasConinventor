# Generación de Poses Visuales

> Uso: Este schema define no solo el nombre de la pose, sino su propósito funcional y las instrucciones visuales para mantener la consistencia.

---

## Instrucción para IA

```text
Basado en la descripción física detallada en este archivo design.json: [PEGAR JSON], genera una imagen del personaje realizando la pose definida en poses_manifest.json bajo el ID [PEGAR ID DE LA POSE, ej: POSE_THINKING]. 

Requisitos estrictos:
- Incluye los 'visual_cues' de la pose: [COPIAR TEXTO DE VISUAL CUES DEL MANIFEST].
- Mantén el 'view_angle' global: [COPIAR VIEW_ANGLE].
- Respeta el estilo artístico y técnica: [COPIAR ART_TECHNIQUE].
- Fondo: [DEFINIR, ej: Blanco puro o Transparente].

No añadas elementos fuera de la descripción física del personaje.
```