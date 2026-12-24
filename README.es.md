# Ensine Uma Vez

[![Ensine Uma Vez](guia/assets/banner-es.jpg)](https://inematds.github.io/ensine-uma-vez/guia/es/)

**🇧🇷 [Português](README.md) · 🇬🇧 [English](README.en.md) · 🇪🇸 [Español](README.es.md)**

## Qué es

Ensine Uma Vez es un kit para convertir una conversación que salió bien en un procedimiento que la IA pueda repetir. Está pensado para quien todavía explica la misma tarea cada semana y quiere empezar a delegarla. Guarda las correcciones, prueba el procedimiento con un caso nuevo y decide cuándo puedes dejar de revisar cada entrega. Úsalo con Claude Code o Codex y con una tarea que ya hayas logrado hacer junto con la IA.

[Paso a paso](https://inematds.github.io/ensine-uma-vez/guia/es/)

## La escala de autonomía

| Nivel | Cómo se realiza el trabajo |
|---|---|
| AL1 | Lo haces por tu cuenta. |
| AL2 | La IA sugiere. Tú ejecutas. |
| AL3 | La IA realiza la tarea contigo, paso a paso. |
| AL4 | La IA sigue el procedimiento guardado y te entrega el resultado para que lo revises. |
| AL5 | La rutina se ejecuta con una regla, un límite y un aviso. Te contactan cuando hay excepciones. |

Clasifica la tarea según lo que puede hacer hoy. Empieza con una rutina pequeña, como convertir notas de una reunión en próximos pasos. Guarda como regla solo la corrección que sirva para la próxima reunión. Prueba el procedimiento en una situación habitual y en otra que deba avisar a una persona.

## Cuánto cuesta

La guía y el kit son gratuitos. Necesitas tener acceso a Claude Code o a Codex, y cada conversación gasta el límite de tu plan. El kit no llama a ninguna API ni cobra por uso. Para saber cuánto cuesta el plan, consulta el precio en el sitio oficial.

- **🧠 IA:** Lee la conversación aprobada, escribe el procedimiento, lo prueba con casos nuevos y corrige lo que falló. Cada ronda gasta el límite de tu plan.
- **⚙️ Programa, sin IA:** El ensayo con reuniones ficticias corre en Python 3 en tu computadora, sin internet y sin IA. Puedes repetirlo cuantas veces quieras.

## Qué incluye el kit

Este kit te ayuda a convertir una tarea que ya salió bien con la IA en un procedimiento que ella pueda repetir, mientras tú decides cuándo darle más autonomía. Para eso, recibes lo siguiente:

**Las piezas principales**

- **[Instrucciones para la IA (en portugués)](skill/ensine-uma-vez/SKILL.md)**: orienta a la IA para sacar de la conversación aprobada los pasos, las verificaciones y el momento de llamarte.
- **[Guía de prueba y mejora (en portugués)](skill/ensine-uma-vez/SKILL.md)**: pide probar con un caso nuevo y un caso incompleto, corrige el paso que falló y repite la ronda.
- **[Reglas para dar autonomía (en portugués)](skill/ensine-uma-vez/SKILL.md)**: exige rondas aprobadas, un límite y una forma de aviso antes de proponer que la rutina funcione sin que revises cada entrega.

**Lo que viene incluido para practicar**

- **[Conversación de ejemplo (en portugués)](exemplos/conversa-aprovada.md)**: muestra un caso ficticio completo: pedido, primer intento, corrección, entrega aprobada y regla guardada.
- **[Programa de ensayo](exemplos/reuniao.py)**: arma la tabla de acciones de una reunión y señala si falta un responsable o una fecha límite válida.
- **[Tres reuniones ficticias](exemplos)**: trae dos reuniones completas y una con una acción sin responsable, para que veas cuándo la rutina llama a una persona.

## Instalación técnica

Abre la carpeta de este kit en Claude Code o Codex. Empieza pidiéndole que lea `skill/ensine-uma-vez/SKILL.md` y `exemplos/conversa-aprovada.md`, y que cree un procedimiento para el ejemplo. Para usarlo con tu trabajo, indícale la conversación y la entrega aprobada que están en tu propia carpeta. Puedes usar la skill directamente desde el archivo o copiarla a la carpeta de skills del agente.

El ensayo determinista usa Python 3 y datos ficticios. Observa la salida de cada nivel y comprueba que el tercer comando devuelve el código 2 y registra un aviso local, sin publicar ni enviar mensajes.

```sh
python3 exemplos/reuniao.py exemplos/reuniao-nova.json --nivel 4 --saida /tmp/ensine-al4
python3 exemplos/reuniao.py exemplos/reuniao-normal.json --nivel 5 --saida /tmp/ensine-al5
python3 exemplos/reuniao.py exemplos/reuniao-excecao.json --nivel 5 --saida /tmp/ensine-al5
```

El ejemplo reproduce la regla de verificación definida previamente. Una tarea real pasa a AL5 cuando las nuevas entregas cumplen los criterios acordados y las excepciones llegan a la persona responsable. Cada equipo define el número de rondas, el límite y el destino autorizado.
