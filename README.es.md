# paper-language · skill de escritura académica

[English](README.md) · [中文](README.zh.md) · [Español](README.es.md)

Un skill de escritura académica para [DeepSeek Harness](https://github.com/Dellop71) (DSH): convierte «cómo lo dice realmente tu propio corpus» en un flujo de trabajo ejecutable para el modelo.

Plugin complementario: [dsh-paper-language](https://github.com/Dellop71/dsh-paper-language). El plugin **inyecta las reglas en el system prompt en cada turno**; este skill aporta el **flujo de trabajo** para una tarea larga de escritura (leer reglas → consultar corpus → redactar → lint).

## Qué corrige

La escritura académica por defecto deriva hacia el registro genérico de IA: `It is worth noting that…`, `plays a crucial role`, `值得注意的是`, `具有重要的理论意义和实践价值`. En el corpus de las revistas objetivo del autor estas fórmulas aparecen **cero veces**. El skill devuelve la prosa a cómo escriben realmente los investigadores del área, con líneas base medidas:

| Métrica | Inglés | Chino |
|---|---|---|
| Longitud de frase, mediana / p90 | 24 / 38 palabras | 59 / 100 caracteres |
| Verbos de afirmación frecuentes | indicate, suggest, demonstrate | 表明 (425), 说明 (109), 结果表明 (98) |
| Transiciones frecuentes | In contrast, However, Compared with | 然而, 此外, 因此, 与…相比 |

## Tres capas de reglas

1. **Léxica** — expresiones prohibidas (`delve`, `shed light on`, `值得注意的是`, `赋能`), cada una con su recuento en el corpus.
2. **Mecánica** — longitud de frase, uso de dos puntos, ubicación de las citas de figuras, «significant» sin prueba estadística.
3. **Retórica** — señalización estructural («se despliega en dos líneas», «dividido en dos ramas») y antítesis («medido por A, no por B»). Ambas aparecen **cero veces** en 16.403 frases chinas; son las construcciones que más suenan a texto generado por máquina.

## Instalación

```bash
# 1) el skill
cp -r paper-language ~/.dsh/skills/          # Windows: %USERPROFILE%\.dsh\skills\

# 2) el plugin complementario (si no, las rutas de los scripts no existen)
git clone https://github.com/Dellop71/dsh-paper-language.git
cd dsh-paper-language
python scripts/build_corpus.py --sci "<dir PDF EN>" --zh "<dir PDF ZH>"
node scripts/install.mjs --check             # comprobación
```

## Contenido

- `SKILL.md` — inglés: condiciones de activación, tres acciones fijas, restricciones duras, convenciones de salida
- `SKILL.zh.md` — chino, mismo contenido
- `manifest.yaml` — manifiesto del skill

El reglamento completo, los patrones de frase y la lista de expresiones prohibidas están en `rules/` del plugin; la búsqueda en el corpus y el lint son sus dos CLI.

## Uso

Instalado, no hace falta recordar comandos: basta decir «escribe/reescribe esta sección» y el skill ejecuta el flujo. Forma explícita:

```
/paper-rules result          # solo los patrones de la sección de resultados
/paper-corpus increased yield --fn result
/paper-lint @draft.md
```

## Cargar la versión en chino por defecto

`SKILL.md` es el punto de entrada por defecto, así que los agentes cargan el texto en inglés. Para que el chino sea el predeterminado, intercambie los nombres dentro de la carpeta del skill:

```bash
cd ~/.dsh/skills/paper-language
mv SKILL.md SKILL.en.md      # conserva el inglés con otro nombre
mv SKILL.zh.md SKILL.md      # el chino pasa a ser la entrada por defecto
```

**El orden importa.** Si ejecuta `mv SKILL.zh.md SKILL.md` primero, sobrescribe el archivo en inglés y lo pierde. Para eliminarlo: `rm SKILL.md && mv SKILL.zh.md SKILL.md`.

`manifest.yaml` no cambia: declara nombre y descripción, no nombres de archivo.

## Licencia

MIT
