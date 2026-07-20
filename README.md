# skills-video-pedro

Colección personal de 8 skills para [Claude Code](https://claude.com/claude-code) — para escribir, pensar, decidir y comunicar mejor. Cada skill se activa sola con sus frases gatillo o la invocas con `/nombre-skill`.

> **Crédito:** estas skills son de [Ishan7390/10skills-video](https://github.com/Ishan7390/10skills-video). Este repo es mi copia/mirror para uso propio, con la atribución al autor original conservada. Las skills se distribuyen tal cual para uso personal y comercial.

---

## Instalación

Cada skill es una carpeta con un `SKILL.md`. Instálalas de dos formas:

**Opción A — copiar la carpeta a tu directorio de skills:**

```bash
git clone https://github.com/Pedro265h/skills-video-pedro.git
cp -r skills-video-pedro/caveman ~/.claude/skills/
# ...repite con cada skill que quieras
```

**Opción B — instalar el paquete `.skill` (carpeta `packaged/`):**

```bash
# Desde archivo local
claude skill install ./packaged/caveman.skill

# Directamente desde la URL
claude skill install https://raw.githubusercontent.com/Pedro265h/skills-video-pedro/main/packaged/caveman.skill
```

Instalar todas de una vez:

```bash
git clone https://github.com/Pedro265h/skills-video-pedro.git
cd skills-video-pedro
for d in */; do [ -f "$d/SKILL.md" ] && cp -r "$d" ~/.claude/skills/; done
```

---

## Las 8 skills

| Skill | Comando | Para qué sirve |
|-------|---------|----------------|
| **Caveman** | `/caveman` | Comunicación ultracomprimida: ~75% menos tokens sin perder precisión técnica. Niveles: `lite`, `full`, `ultra`, `wenyan-*`. |
| **Decision Framer** | `/decision-framer` | Rompe la parálisis por análisis: reencuadra la decisión real, las opciones (incluidas las que no viste), los 3 criterios que importan, las 2 incógnitas que te harían cambiar de opinión y tu default honesto. |
| **Expand & Contract** | `/expand-and-contract` | Define el alcance de una idea: primero la expande a todo lo que *podría* incluir, luego clasifica cada parte en Core / Nice-to-have / Maybe later / Out. |
| **Find Skills** | `/find-skills` | Descubre e instala skills según lo que intentas hacer. |
| **Hook Forge** | `/hook-forge` | Genera 10 hooks para cualquier contenido, cada uno con un gatillo psicológico distinto (curiosidad, pérdida, contraste, especificidad, controversia…). |
| **Humanizer** | `/humanizer` | Elimina señales de escritura de IA (símbolos inflados, lenguaje promocional, guiones em, regla de tres, vocabulario típico de IA…). |
| **Infographic Builder** | `/infographic-builder` | Construye una infografía HTML de un solo archivo, autocontenida, desde texto o datos. Tipos: proceso, stats, comparación, timeline, jerarquía, ciclo, listicle, anatomía. |
| **Karpathy Guidelines** | `/karpathy-guidelines` | Buenas prácticas para reducir errores comunes de LLM al programar: cambios quirúrgicos, no sobre-complicar, definir "listo" verificable, no dejar trabajo a medias. |

---

## Referencia rápida de auto-activación

| Skill | Frases que la disparan |
|-------|------------------------|
| Caveman | "caveman mode", "menos tokens", "sé breve" |
| Decision Framer | "should I", "estoy entre X e Y", "ayúdame a decidir" |
| Expand & Contract | "qué está en scope", "ayúdame a acotar esto" |
| Find Skills | "busca una skill para", "hay una skill que…" |
| Hook Forge | "escribe hooks para", "dame hooks" |
| Humanizer | "humaniza esto", "quita el tono de IA" |
| Infographic Builder | "haz una infografía", "visualiza esto" |
| Karpathy Guidelines | Se auto-activa en tareas de código |

---

## Licencia

Skills provistas tal cual, para uso personal y comercial. Autoría original: [Ishan7390](https://github.com/Ishan7390/10skills-video).
