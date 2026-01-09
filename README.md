# 🐾 Sistema de Documentación para Mascotas

> **"Oportunidad de identidad y vida a los proyectos de software."**  
> Este estándar permite documentar y dar vida a los acompañantes visuales (mascotas) de nuestras aplicaciones, asegurando consistencia visual, identidad única y un flujo de trabajo optimizado.

---

## 📂 Estructura recomendada para la documentación 

Toda la información del acompañante reside en la carpeta `/pet`

```text
pet/
├── assets/               <-- Recursos finales (PNG, SVG).
│   ├── avatar.png        <-- Foto de perfil/principal.
│   ├── sheet.png         <-- Sprite sheet con las 5 poses (recomendable: versionar con el prefijo vXXX.png).
│   └── wallpaper.png     <-- Fondos o artes promocionales.
├── sketches/             <-- Proceso creativo (Bocetos, moodboards).
├── identity.md           <-- Historia, voz y tono.
├── design.json           <-- Tokens técnicos y descripción física.
├── poses_manifest.json   <-- Mapeo de estados de la app.
└── references.txt        <-- Inspiración y registro de autoría.
```

> Los valores de los archivos actuales son solo una plantilla, puede clonar el repositorio y construir los suyos.

---

## 🚀 Onboarding: Protocolo de Creación

Sigue estos pasos para integrar una nueva mascota a tu proyecto:

### 1. Definición Conceptual (Identity)
Crea el archivo `identity.md`. Define quién es, cómo habla y por qué existe. 
- [ ] Crea el archivo `identity.md` usando la sección **A. Identidad y Concepto**.
- [ ] Define su **Nombre**, **Personalidad** y **Tono de voz**.
- [ ] *Tip:* Si no tienes ideas, usa el **Prompt de Generador de Mensajes** para probar cómo "hablaría" el personaje.
*¿Es un mentor serio o un compañero caótico?*

### 2. Moodboard y Referencias
Antes de diseñar, documenta tus fuentes en `references.txt`. Esto asegura que el estilo sea coherente y original. Guarda tus ideas iniciales en `sketches/`.
- [ ] Busca 3 referentes visuales y llena el archivo `references.txt`.
- [ ] Realiza bocetos rápidos o busca inspiración y guárdalos en la carpeta `sketches/`.

### 3. Ficha Técnica (ADN)
Genera el `design.json`. Este archivo es crucial para la consistencia técnica (colores HEX, proporciones, estilo de línea). Puedes usar los **Prompts de IA** incluidos en el manual para automatizar este paso.


### 4. Producción de Assets
Crea el set de poses básicas en `assets/`.
- **Necesarias:** `Idle`, `Success`, `Error`, `Thinking`, `Warning`.


### 5. Mapeo de Comportamiento
Configura el `poses_manifest.json` para que tu aplicación sepa exactamente qué archivo mostrar según el estado de la interfaz.

---

## 🎨 Anexo: Estándar de Poses (v1)

Para mantener un lenguaje común entre proyectos, utilizamos estas 5 poses base:

1. **Neutral / Idle:** Estado de espera.
2. **Success / Happy:** Tarea completada.
3. **Error / Alert:** Algo salió mal.
4. **Thinking / Loading:** Procesando información.
5. **Warning:** Alerta o acción irreversible.

---

## 🤖 Herramientas y Prompts

Este manual incluye una serie de herramientas y prompts optimizados para IA (ChatGPT, DALL-E, Midjourney) que facilitan la creación de los archivos `.json` y los assets visuales.

*   **Diseño:** Figma (Vectores), Paint(Bocetos), Gemini,ChatGPT,... (Generación), Aseprite (Pixel Art).
*   **Documentación:** VS Code/Bloc de Notas (para editar JSON/MD), Notion (para visualización amena|opcional).
*   **Color:** Adobe Color o Coolors.co para extraer los HEX.

---

## 🛠 Mantenimiento
Si el personaje evoluciona (v2.0), asegúrate de actualizar el campo `version` en `design.json` y guardar las versiones anteriores en una carpeta de histórico dentro de `sketches/`.

---

> 🐇 Coninventor