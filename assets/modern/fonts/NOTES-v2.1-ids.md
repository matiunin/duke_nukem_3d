# NOTES-v2.1-ids — подписи/ID MINIFONT и THREEBYFIVE (сверка)

Заменяет таблицы подписей этих двух наборов в `NOTES-v2.1.md` (IoU/яркость там не менялись, картинки не тронуты).

## Источники сверки
- **NAMES.H**: `#define THREEBYFIVE 3010`, `#define MINIFONT 3072` (строки 607, 610). Имён для отдельных тайлов внутри наборов в NAMES.H нет.
- **GAME.C `minitext()` (стр. ~276) и `minitextshade()` (~292)**: `*t = toupper(*t); if(*t==32) {x+=5; continue;} else ac = *t - '!' + MINIFONT;` → тайл = MINIFONT + (ASCII − 33). Пробел тайла не имеет (сдвиг 5 px). Символы a–z приводятся к верхнему регистру, поэтому строчных тайлов в MINIFONT нет (MINIFONT+64…+89 = 3136–3161 в shareware GRP отсутствуют, CSV это подтверждает).
- **PREMAP.C (стр. 171)**: кэшируются `MINIFONT .. MINIFONT+62` (i < MINIFONT+63), т.е. +63 не предзагружается.
- **GAME.C `invennum()`, `weaponnum()`, `weaponnum999()`, `orderweaponnum()`**: `THREEBYFIVE + (цифра − '0')` для цифр 0–9; `THREEBYFIVE+ind+1` — номер слота оружия; `THREEBYFIVE+10` рисуется сразу после номера слота (x-3, у weaponnum999 x-4); `THREEBYFIVE+11` рисуется между двумя счётчиками (x+9) в `weaponnum`.
- **ART-тайлы** (shareware duke.grp, TILES*.ART): форма каждого тайла сверена пиксельным дампом (3x5 битмапы) с символом из формулы.

## THREEBYFIVE
| тайл | ID | символ | источник сверки |
|---|---|---|---|
| 3010 | THREEBYFIVE+0 | 0 | GAME.C: `THREEBYFIVE+dabuf[k]-'0'`; ART 3x5 — цифра 0 |
| 3011 | THREEBYFIVE+1 | 1 | GAME.C: `THREEBYFIVE+dabuf[k]-'0'`; ART 3x5 — цифра 1 |
| 3012 | THREEBYFIVE+2 | 2 | GAME.C: `THREEBYFIVE+dabuf[k]-'0'`; ART 3x5 — цифра 2 |
| 3013 | THREEBYFIVE+3 | 3 | GAME.C: `THREEBYFIVE+dabuf[k]-'0'`; ART 3x5 — цифра 3 |
| 3014 | THREEBYFIVE+4 | 4 | GAME.C: `THREEBYFIVE+dabuf[k]-'0'`; ART 3x5 — цифра 4 |
| 3015 | THREEBYFIVE+5 | 5 | GAME.C: `THREEBYFIVE+dabuf[k]-'0'`; ART 3x5 — цифра 5 |
| 3016 | THREEBYFIVE+6 | 6 | GAME.C: `THREEBYFIVE+dabuf[k]-'0'`; ART 3x5 — цифра 6 |
| 3017 | THREEBYFIVE+7 | 7 | GAME.C: `THREEBYFIVE+dabuf[k]-'0'`; ART 3x5 — цифра 7 |
| 3018 | THREEBYFIVE+8 | 8 | GAME.C: `THREEBYFIVE+dabuf[k]-'0'`; ART 3x5 — цифра 8 |
| 3019 | THREEBYFIVE+9 | 9 | GAME.C: `THREEBYFIVE+dabuf[k]-'0'`; ART 3x5 — цифра 9 |
| 3020 | THREEBYFIVE+10 | `:` (разделитель «слот : счёт») | GAME.C: рисуется после номера слота оружия; ART 1x3 = верхняя и нижняя точка. Название символа в коде не задано — по форме (двоеточие) |
| 3021 | THREEBYFIVE+11 | `/` (разделитель «текущий/макс») | GAME.C `weaponnum`: между num1 и num2; ART 4x5 = диагональ «/» |

## MINIFONT (ID = MINIFONT+N, символ = chr(33+N))
| тайл | ID | символ | источник сверки |
|---|---|---|---|
| 3072 | MINIFONT+0 | `!` (33) | GAME.C minitext (ASCII−33); ART совпадает |
| 3073 | MINIFONT+1 | `"` (34) | GAME.C minitext (ASCII−33); ART совпадает |
| 3074 | MINIFONT+2 | `#` (35) | GAME.C minitext (ASCII−33); ART совпадает |
| 3075 | MINIFONT+3 | `$` (36) | GAME.C minitext (ASCII−33); ART совпадает |
| 3076 | MINIFONT+4 | `%` (37) | GAME.C minitext (ASCII−33); ART совпадает |
| 3077 | MINIFONT+5 | `&` (38) | GAME.C minitext (ASCII−33); ART совпадает |
| 3078 | MINIFONT+6 | `'` (39) | GAME.C minitext (ASCII−33); ART совпадает |
| 3079 | MINIFONT+7 | `(` (40) | GAME.C minitext (ASCII−33); ART совпадает |
| 3080 | MINIFONT+8 | `)` (41) | GAME.C minitext (ASCII−33); ART совпадает |
| 3081 | MINIFONT+9 | `*` (42) | GAME.C minitext (ASCII−33); ART совпадает |
| 3082 | MINIFONT+10 | `+` (43) | GAME.C minitext (ASCII−33); ART совпадает |
| 3083 | MINIFONT+11 | `,` (44) | GAME.C minitext (ASCII−33); ART совпадает |
| 3084 | MINIFONT+12 | `-` (45) | GAME.C minitext (ASCII−33); ART совпадает |
| 3085 | MINIFONT+13 | `.` (46) | GAME.C minitext (ASCII−33); ART совпадает |
| 3086 | MINIFONT+14 | `/` (47) | GAME.C minitext (ASCII−33); ART совпадает |
| 3087 | MINIFONT+15 | `0` (48) | GAME.C minitext (ASCII−33); ART совпадает |
| 3088 | MINIFONT+16 | `1` (49) | GAME.C minitext (ASCII−33); ART совпадает |
| 3089 | MINIFONT+17 | `2` (50) | GAME.C minitext (ASCII−33); ART совпадает |
| 3090 | MINIFONT+18 | `3` (51) | GAME.C minitext (ASCII−33); ART совпадает |
| 3091 | MINIFONT+19 | `4` (52) | GAME.C minitext (ASCII−33); ART совпадает |
| 3092 | MINIFONT+20 | `5` (53) | GAME.C minitext (ASCII−33); ART совпадает |
| 3093 | MINIFONT+21 | `6` (54) | GAME.C minitext (ASCII−33); ART совпадает |
| 3094 | MINIFONT+22 | `7` (55) | GAME.C minitext (ASCII−33); ART совпадает |
| 3095 | MINIFONT+23 | `8` (56) | GAME.C minitext (ASCII−33); ART совпадает |
| 3096 | MINIFONT+24 | `9` (57) | GAME.C minitext (ASCII−33); ART совпадает |
| 3097 | MINIFONT+25 | `:` (58) | GAME.C minitext (ASCII−33); ART совпадает |
| 3098 | MINIFONT+26 | `;` (59) | GAME.C minitext (ASCII−33); ART совпадает |
| 3099 | MINIFONT+27 | `<` (60) | GAME.C minitext (ASCII−33); ART совпадает |
| 3100 | MINIFONT+28 | `=` (61) | GAME.C minitext (ASCII−33); ART совпадает |
| 3101 | MINIFONT+29 | `>` (62) | GAME.C minitext (ASCII−33); ART совпадает |
| 3102 | MINIFONT+30 | `?` (63) | GAME.C minitext (ASCII−33); ART совпадает |
| 3103 | MINIFONT+31 | `@` (64) | GAME.C minitext (ASCII−33); ART совпадает |
| 3104 | MINIFONT+32 | `A` (65) | GAME.C minitext (ASCII−33); ART совпадает |
| 3105 | MINIFONT+33 | `B` (66) | GAME.C minitext (ASCII−33); ART совпадает |
| 3106 | MINIFONT+34 | `C` (67) | GAME.C minitext (ASCII−33); ART совпадает |
| 3107 | MINIFONT+35 | `D` (68) | GAME.C minitext (ASCII−33); ART совпадает |
| 3108 | MINIFONT+36 | `E` (69) | GAME.C minitext (ASCII−33); ART совпадает |
| 3109 | MINIFONT+37 | `F` (70) | GAME.C minitext (ASCII−33); ART совпадает |
| 3110 | MINIFONT+38 | `G` (71) | GAME.C minitext (ASCII−33); ART совпадает |
| 3111 | MINIFONT+39 | `H` (72) | GAME.C minitext (ASCII−33); ART совпадает |
| 3112 | MINIFONT+40 | `I` (73) | GAME.C minitext (ASCII−33); ART совпадает |
| 3113 | MINIFONT+41 | `J` (74) | GAME.C minitext (ASCII−33); ART совпадает |
| 3114 | MINIFONT+42 | `K` (75) | GAME.C minitext (ASCII−33); ART совпадает |
| 3115 | MINIFONT+43 | `L` (76) | GAME.C minitext (ASCII−33); ART совпадает |
| 3116 | MINIFONT+44 | `M` (77) | GAME.C minitext (ASCII−33); ART совпадает |
| 3117 | MINIFONT+45 | `N` (78) | GAME.C minitext (ASCII−33); ART совпадает |
| 3118 | MINIFONT+46 | `O` (79) | GAME.C minitext (ASCII−33); ART совпадает |
| 3119 | MINIFONT+47 | `P` (80) | GAME.C minitext (ASCII−33); ART совпадает |
| 3120 | MINIFONT+48 | `Q` (81) | GAME.C minitext (ASCII−33); ART совпадает |
| 3121 | MINIFONT+49 | `R` (82) | GAME.C minitext (ASCII−33); ART совпадает |
| 3122 | MINIFONT+50 | `S` (83) | GAME.C minitext (ASCII−33); ART совпадает |
| 3123 | MINIFONT+51 | `T` (84) | GAME.C minitext (ASCII−33); ART совпадает |
| 3124 | MINIFONT+52 | `U` (85) | GAME.C minitext (ASCII−33); ART совпадает |
| 3125 | MINIFONT+53 | `V` (86) | GAME.C minitext (ASCII−33); ART совпадает |
| 3126 | MINIFONT+54 | `W` (87) | GAME.C minitext (ASCII−33); ART совпадает |
| 3127 | MINIFONT+55 | `X` (88) | GAME.C minitext (ASCII−33); ART совпадает |
| 3128 | MINIFONT+56 | `Y` (89) | GAME.C minitext (ASCII−33); ART совпадает |
| 3129 | MINIFONT+57 | `Z` (90) | GAME.C minitext (ASCII−33); ART совпадает |
| 3130 | MINIFONT+58 | `[` (91) | GAME.C minitext (ASCII−33); ART совпадает |
| 3131 | MINIFONT+59 | `\` (92) | GAME.C minitext (ASCII−33); ART совпадает |
| 3132 | MINIFONT+60 | `]` (93) | GAME.C minitext (ASCII−33); ART совпадает |
| 3133 | MINIFONT+61 | `^` (94) | GAME.C формула; ART 3x2 = «^» |
| 3134 | MINIFONT+62 | `_` (95) | GAME.C формула; ART 4x5 = нижняя линия «_» |
| 3135 | MINIFONT+63 | ``` (96) | GAME.C формула даёт 0x60 «`»; ART 1x5 — одна точка внизу, пиксель-в-пиксель как «.» (3085). НЕ подтверждено, что это именно «`»; в PREMAP не кэшируется |

## Что изменилось относительно прежних подписей
- MINIFONT: все 64 подписи (chr(33+N)) **совпали** с прежними «ASCII-вывод по виду»; теперь они подтверждены формулой из `minitext` и формой тайлов. Правок символов нет. Ранее помеченные как неточные 3133–3135: 3133 «^» и 3134 «_» подтверждены; 3135 — формула даёт «`», но арт выглядит как «.» (см. ниже).
- THREEBYFIVE: 3010–3019 — цифры 0–9 (подтверждено кодом); 3020 и 3021 раньше были без подписи «(THREEBYFIVE+10/+11)» — теперь `:` и `/`.
- Строчные и пробел: тайлов нет (код приводит к верхнему регистру / сдвигает курсор).

## Не подтверждено
- 3135 (MINIFONT+63): по коду «`» (ASCII 96), по ART — точка; нет способа проверить в исходниках, используется ли тайл (PREMAP его не кэширует, строк с «`» в игровых текстах не искал).
- 3020: название символа в коде не задано; «:» выведено по назначению (разделитель) и форме (1x3, две точки).
- Остальные тайлы MINIFONT: символ подтверждён формулой; соответствие формы символу — моя визуальная сверка 3x5-дампа (спорных нет, кроме 3135).
- 3162–3165 (после MINIFONT) к шрифту не относятся, не разбирались.
