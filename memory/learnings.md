# learnings.md — olympiad-navigator

_Память проекта. После каждой значимой сессии добавляй одну строку. Формат: `YYYY-MM-DD: [вывод]`_

Перед сложными решениями агент должен прочитать этот файл и учесть накопленный опыт.

---

## Выводы

2026-06-17: `questions.ts` — монолитный файл с 50+ вопросами без полей source/year/olympiad_name; первый шаг — перенести в Supabase
2026-06-17: `patternAnalysis.ts` уже считает typeDistribution и topThemes — расширить до accuracy_by_category не дорого
2026-06-17: проект собран на Lovable (Vite+React+shadcn) — UI-итерации быстрее через Lovable, а не вручную
2026-06-17: localStorage — потолок для многопользовательского сценария; нужна миграция на Supabase sessions
2026-06-17: `bio-olimp-trainer-plus` и есть olympiad-navigator — оба репо об одном, нужно определиться с единым названием
