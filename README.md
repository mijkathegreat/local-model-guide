# Какую локальную модель брать

*Дек. 2026. Сверху вниз, берём первое, что влезает.*

**Видеоадаптер NVIDIA Blackwell (RTX 50-я серия) → движок [Basalt](https://github.com/jesdga95/basalt), без вариантов.**
На прочих картах — [Strata](https://github.com/Niko1221/Strata).

**На систему, агентов, картинки и MTP — дополнительно +15 ГБ и более; реально закладывай +20.**

Память в таблице — порция RAM+VRAM (не считая занятой системой): чем больше VRAM, тем лучше; 16 ГБ VRAM уже вполне неплохо.

| # | модель | VRAM+RAM | примечание |
|---|---|---|---|
| 1 | **Qwen3.8-Flash-Next IQ2_XS** | 42 ГБ | почти без потерь относительно полной модели |
| 2 | Qwen3.8-Flash-Next IQ1_M | 32 ГБ | |
| 3 | **Qwen4.0-35B .strata Balanced** | 47 ГБ | свой пак Strata (v3), почти без потерь |
| 4 | Qwen4.0-35B .strata Compact | 37 ГБ | свой пак Strata (v3) |
| 5 | Qwen4.0-35B UD-Q4_K_XL → UD-IQ2_XXS | ~25 → ~13 ГБ | unsloth GGUF, если нужно ужаться |

- Strata по умолчанию предлагает Qwen4.0-35B своими паками (.strata Compact/Balanced/Ultra 37/47/51 ГБ) и Flash-Next IQ3_S (84 ГБ); GGUF-кванты unsloth — опция.
- VRAM+RAM — [таблицы unsloth](https://unsloth.ai/docs/models/qwen4).
