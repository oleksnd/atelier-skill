# Источники и лицензии

Atelier собран из открытых скилов. Из всех источников взят только текст инструкций: скрипты, хуки, бинарники, демо, установщики и обращения к сети выброшены. Ничего из источников не запускалось и не устанавливалось. Каждый источник перед разбором проверен на подлинность и вредоносные инструкции.

| Источник | Версия | Лицензия | Что взято | Куда |
| --- | --- | --- | --- | --- |
| [Nutlope/hallmark](https://github.com/Nutlope/hallmark) | коммит `04977e1` | MIT, авторы Hallmark | анатомия по задаче посетителя, сетка и размеры, позы первого экрана, композиции секций, «пол», честные заглушки, своё направление; переписано по-русски | `layout.md`, `visual.md`, `build.md`, `checklist.md` |
| [Leonxlnx/taste-skill](https://github.com/Leonxlnx/taste-skill) (tasteskill 2.5.1) | коммит `952435f` | MIT, © 2026 Leonxlnx | метод копирайтинга: лист фактов, голос, регистры, ходы для секций, штампы, бюджет приёмов; сокращено и переведено, добавлена русская специфика | `copy.md` |
| [emilkowalski/skills](https://github.com/emilkowalski/skills): emil-design-eng, animate, choreograph, fix-layout-shift | коммиты `64eb3de`, `f2a50de` | автор Emil Kowalski | решения об анимации, кривые и длительности, хореография группы, рецепты, правила против сдвигов вёрстки; пересказано своими словами | `motion.md`, `build.md` |
| [google-gemini/demolab](https://github.com/google-gemini/demolab): gemini-frontend-design | коммит `6a5e364` | Apache-2.0, © Google | дисциплина размеров, «шире бежевого», героические позы «Монумент», «Глубина», открытие рабочих поверхностей без героя, меню над героем; пересказано своими словами | `layout.md`, `visual.md` |
| [benjitaylor/skills](https://github.com/benjitaylor/skills): Stageshow 1.1.1 (через нашу адаптацию stageshow-lite) | коммит `299140f` | MIT, © 2026 Benji Taylor | правила «продукта, собранного в HTML»: пять провалов, бюджет настоящих строк, кадрирование, только выдуманные данные | `visual.md`, § 5 |
| [ibelick/skills](https://github.com/ibelick/skills): baseline-ui, fixing-metadata, fixing-motion-performance, create-design-md | коммит `d6b14c3` | MIT, © 2026 Julien Thibeaut | снятие мерок с живого референса через вычисленные стили, карточка для соцсетей, safe-area и шкала `z-index`, производительность движения (скролл-таймлайны, `will-change`, размытие, паузы циклов); пересказано своими словами | `SKILL.md`, `build.md`, `motion.md` |
| [pbakaus/impeccable](https://github.com/pbakaus/impeccable) | коммит `e133001` | идеи, без текста | типы поверхностей, «правка сохраняет, редизайн заменяет», пол перед правкой, один раз сказать о недоступном инструменте, рецензент без истории | `SKILL.md`, `checklist.md` |
| Наши скилы landing-craft и ui-motion-craft | — | наши | процесс (бриф, референс, спека, сборка, проверка, отчёт), режимы правок, признаки шаблонного дизайна | `SKILL.md`, `visual.md` |

Не взято: MengTo/beautiful-shadows (польза слишком мала), frontend-design от Anthropic (и так есть у всех).

Изменения относительно источников: материал сокращён, переведён на русский, противоречия между источниками сведены к одному правилу (например высота секций в `svh`, а не `dvh`; русское тире сохраняется; «брови» запрещены по умолчанию), удалены все ссылки на скрипты, наборы ассетов и внешние сервисы.

---

## Тексты лицензий MIT

### Nutlope/hallmark

MIT License. Copyright (c) the Hallmark authors; точная строка копирайта в файле LICENSE оригинала на коммите `04977e1`.

### Leonxlnx/taste-skill

MIT License. Copyright (c) 2026 Leonxlnx.

### benjitaylor/skills (Stageshow)

MIT License. Copyright (c) 2026 Benji Taylor.

### ibelick/skills

MIT License. Copyright (c) 2026 Julien Thibeaut.

Для всех четырёх:

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
