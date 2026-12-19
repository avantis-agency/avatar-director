# Avatar Director: avatares de IA que parecen personas reales, para cualquier nicho. Gratis.

[Português](README.md) | [English](README.en.md) | [中文](README.zh.md) | [हिन्दी](README.hi.md) | [Español](README.es.md) | [العربية](README.ar.md)

Tú indicas el nicho, el público y el tono. Avatar Director te devuelve la ficha de identidad del avatar y todos los prompts, del rostro a la toma de video, con los candados que impiden que el rostro cambie y que la piel parezca de plástico. Y revisa cada toma antes de que publiques.

**Gratis. Funciona con el generador que ya usas. Sin clave de API.**

```bash
npx squads add avantis-agency/avatar-director/avatar-director -y
```

---

### El avatar de IA que "casi" parece real

Generas un rostro atractivo. En la segunda imagen ya es otra persona. En el video el lunar cambia de lado, la taza cambia de color, aparece un sexto dedo, el celular que grababa surge en el cuadro y la piel tiene ese brillo de filtro que delata a la máquina en el primer segundo. Entonces agregas "ultra realistic, 8K, hyperdetailed" al prompt y empeora.

El problema no es la herramienta. Es la falta de método: nadie fijó la identidad, nadie quitó lo artificial y nadie revisó la toma cuadro por cuadro.

**Avatar Director** es el mind-clone *Ultrarealistic Avatar Director* convertido en squad. Trae un método cerrado, del briefing a la toma aprobada, en el que cada regla nació de un defecto real visto en producción.

### Para quién es

- **Creadores y marcas** que quieren un rostro fijo para Reels, TikTok y Shorts sin salir en cámara.
- **Community managers y agencias** que crean avatares para clientes de nichos distintos (fitness, finanzas, salud, bienes raíces, educación, belleza).
- **Infoproductores y e-commerce** que necesitan UGC con el mismo rostro en decenas de escenas.
- **Quien ya genera imagen y video con IA** y se cansó de que el rostro cambie de una toma a otra.

**No es para** guiones, copy, edición de video, clonación de voz ni el rostro de una persona real sin autorización. Avatar Director se encarga de la parte visual y de la identidad.

### Qué recibes

- **Ficha de identidad** del avatar, llenada para tu nicho: edad, fenotipo, piel, ojos, cabello, marcas únicas y accesorios descritos por el lado del cuadro, lo que nunca cambia y el candado de color. Se convierte en un bloque en inglés que entra igual en todo prompt.
- **Prompt del rostro base,** con la lista de lo que hay que quitar (filtro, HDR, bokeh, luz de estudio) y la regla para elegir la referencia oficial.
- **Hoja de referencia de 3 paneles** en gris #808080: primer plano 3/4 grande, cuerpo de frente, cuerpo de espaldas. No 24 paneles, que hacen variar el rostro.
- **Still de escena en 4 bloques** (identidad, escena, realismo, cierre), con estética de celular, luz con fuente en la escena y espacio libre arriba para el texto.
- **Cuadro final** para el método inicio+fin: ojos abiertos, marcas nítidas, objetos en el mismo lugar.
- **Prompt de la toma de video,** sin habla o hablada: habla desde el primer cuadro, sin sonido de fondo, sin música, con la regla de cortar antes del defecto y el acabado de voz.
- **Serie con cambio de ropa:** el mismo rostro en varios looks, un cambio a la vez.
- **QC en 6 keyframes:** ojos, marcas, dedos, objetos, boca y encuadre, con veredicto APROBADO, APROBADO CON CORTE o REHACER.
- **Dos ejemplos completos** (entrenador personal y finanzas personales) para que veas el resultado antes de empezar.
- **El mind-clone completo** (5 capas de DNA), para quien usa Nirvana-OS y quiere el clon en su biblioteca.

### Antes y después

| Problema | Sin método | Con Avatar Director |
|---|---|---|
| El rostro cambia entre imágenes | describir el rostro en texto en cada prompt | una referencia adjunta + bloque de identidad fijo |
| Piel de plástico | acumular "ultra realistic, 8K" | quitar filtro, HDR, bokeh y luz de estudio; pedir poros y ruido de celular |
| Lunar o arete cambia de lado | "lunar en la mejilla izquierda" | rasgo descrito por el lado del cuadro |
| El objeto cambia en el video | el avatar toma, bebe, suelta | objeto quieto en la mano, declarado como fijo en el prompt |
| El celular aparece en el cuadro | "grabado con el celular" | apertura "in a silent candid moment" |
| Defecto descubierto después de publicar | ver el video una vez | 6 keyframes revisados, corte antes del defecto |

### Prueba: lo que verificas antes de confiar

- **Método de producción real.** El DNA se compiló a partir de una serie de videos con el mismo avatar: cada candado del método (un adjunto de rostro por still, hoja de 3 paneles, objeto quieto, corte antes del bug) nació de un defecto visto en una toma. Todo está abierto en `data/mind-clone/`.
- **Validado.** `squads validate` da **SAFE** para el squad, y el validador de Nirvana-OS lo admite sin errores.
- **Abierto y solo texto.** Nada se ejecuta en tu computadora más allá de lo que pidas. Lee cada archivo antes de usarlo. Licencia MIT.
- **Ejemplos en el paquete.** Los dos ejemplos en `examples/` muestran la ficha y los prompts listos para pegar.

### Instalar

Necesitas Node.js (para `npx`) y un agente de IA que lea squads: Claude Code, Codex o Gemini CLI. Los miembros del Genesis Circle con Nirvana-OS siguen la opción B.

**Opción A: Claude Code, sin Nirvana (2 pasos)**

1. Descarga el squad. Va a la carpeta `squads/avatar-director` dentro de la carpeta donde ejecutes el comando.

```bash
cd ~
npx squads add avantis-agency/avatar-director/avatar-director -y
```

El mismo comando ya crea un comando del agente en Claude Code (carpeta `.claude/commands/ava/`): en el chat, escribe `/` y busca `ultrarealistic-avatar-director`.

2. Instálalo también como subagente de Claude Code (opcional, para llamarlo por su nombre en cualquier proyecto).

```bash
mkdir -p ~/.claude/agents
cp ~/squads/avatar-director/agents/ultrarealistic-avatar-director.md ~/.claude/agents/
```

En Windows (PowerShell): `New-Item -ItemType Directory -Force $HOME\.claude\agents; Copy-Item $HOME\squads\avatar-director\agents\ultrarealistic-avatar-director.md $HOME\.claude\agents\`

**Opción B: con Nirvana-OS (3 pasos)**

```bash
cd ~
npx squads add avantis-agency/avatar-director/avatar-director -y
nrv validate squad avatar-director --fix
nrv activate avatar-director
```

¿Quieres también el mind-clone en tu biblioteca? Copia `~/squads/avatar-director/data/mind-clone/ultrarealistic-avatar-director` a `~/businesses/_library/dna/` y ejecuta `nrv validate mind-clone ultrarealistic-avatar-director --fix`.

| Si aparece | Haz esto |
|---|---|
| `npx` no se reconoce | Instala Node.js LTS (`winget install OpenJS.NodeJS.LTS` en Windows, `brew install node` en macOS) y cierra y abre la terminal. |
| `No squad.yaml found` | Revisa el comando: la ruta termina en `/avatar-director/avatar-director`. |
| El agente no aparece en Claude Code | Cierra y abre Claude Code después de copiar el archivo a `~/.claude/agents/`. |

**¿Descargaste con el botón ".zip" de squads.sh?** Descomprime la carpeta `avatar-director` dentro de `~/squads/` y sigue desde el paso 2 de tu opción. Este paquete es solo texto, así que el zip trae todo.

### Primer avatar en 3 pasos

1. **Pide en el chat:** "usa ultrarealistic-avatar-director: quiero un avatar para el nicho de &lt;tu nicho&gt;, hablando con &lt;tu público&gt;, tono &lt;tu tono&gt;". En Nirvana el comando es `*criar-avatar`.
2. **Revisa la ficha.** Marca lo que decidió por ti y pregunta solo lo que cambia el rostro. Genera el rostro base en tu generador y elige la referencia con la regla que te da.
3. **Pide la escena y la toma** (`*frame`, `*frame-final`, `*take`), genera en tu generador de video y envía los cuadros al `*qc` antes de publicar.

### Comandos

| Comando | Qué hace |
|---|---|
| `*criar-avatar` | Briefing → ficha → rostro base → hoja → QC |
| `*ficha` | Ficha de identidad |
| `*rosto-base` | Prompt del rostro base |
| `*sheet` | Hoja de 3 paneles |
| `*frame` | Still de escena en 4 bloques |
| `*frame-final` | Cuadro final para inicio+fin |
| `*take` | Prompt de video, sin habla o hablado |
| `*qc` | QC en 6 keyframes |
| `*serie` | Serie con cambio de ropa |

### Qué hay dentro

**Agente**

| Agente | Rol | Archetype |
|---|---|---|
| `ultrarealistic-avatar-director` | Dirige el avatar del briefing a la toma aprobada, con el DNA completo del clon | Builder |

**Tasks**

| Task | Entrega | atomic_layer |
|---|---|---|
| `fillIdentityCard()` | ficha de identidad + identity lock | Molecule |
| `writeBaseFacePrompt()` | prompt del rostro base | Atom |
| `writeReferenceSheetPrompt()` | prompt de la hoja de 3 paneles | Atom |
| `writeSceneStillPrompt()` | still en 4 bloques + location plate | Molecule |
| `writeClosingFramePrompt()` | cuadro final | Atom |
| `writeVideoTakePrompt()` | prompt de la toma + acabado de voz | Molecule |
| `runAvatarVisualQc()` | QC en 6 keyframes | Molecule |
| `writeWardrobeSeriesPrompt()` | serie con cambio de ropa | Atom |

**Workflows**

| Workflow | Secuencia |
|---|---|
| `create-avatar` | ficha → rostro base → hoja → QC |
| `produce-avatar-take` | still → cuadro final → toma → QC |
| `avatar-series` | cambio de ropa → QC |

```text
avatar-director/
├── squad.yaml
├── agents/ultrarealistic-avatar-director.md
├── tasks/            8 tasks
├── workflows/        3 workflows
├── templates/        identity-card.md, four-block-prompt.md
├── checklists/       six-keyframe-qc.md
├── examples/         avatar-personal-trainer.md, avatar-financas-pessoais.md
├── config/
└── data/mind-clone/ultrarealistic-avatar-director/
```

### Herramientas

Funciona con cualquier generador competente. Los prompts salen en inglés, listos para pegar. Ejemplos: Nano Banana Pro para imagen; Veo 3.1 (modo Frames), Kling o Meta Muse para video. ffmpeg es opcional, solo para extraer los keyframes del QC y aplicar el acabado de voz.

### Uso responsable

- Avatar Director no crea el rostro de una persona real sin consentimiento documentado, ni desnudos, contenido sexual o violento, ni avatares infantiles.
- Marca el contenido como generado por IA en la plataforma (TikTok, Instagram, Facebook y YouTube tienen la etiqueta) y revisa las reglas del país donde publicas.
- No promete vistas, seguidores ni ventas.

### Licencia y créditos

MIT. Mind-clone *Ultrarealistic Avatar Director* compilado por la Fábrica de Gênios de Nirvana-OS; squad publicado por avantis-agency. Combina con **EditAi**, también gratis en squads.sh, para editar las tomas: `npx squads add avantis-agency/editai/editai -y`.

### Descárgalo ahora

Es gratis, se instala en 2 pasos y tu próximo avatar sale con el rostro fijo.

```bash
npx squads add avantis-agency/avatar-director/avatar-director -y
```
