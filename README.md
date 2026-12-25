# RetroBat Shaders — Sonkun (standalone)

**Русский** | [English](README.en.md)

Самостоятельная (standalone) адаптация шейдеров **Sonkun CRT Guest Advanced HD** для **RetroBat** с готовыми наборами шейдеров (*shader sets*), которые сами подбирают пресет под каждую систему.

Пак не зависит от обновлений RetroBat и RetroArch: все пресеты лежат в `sonkunC`, а все нужные им шейдеры — в собственной папке `crtC`. Стандартная папка `crt` и остальные шейдеры RetroBat не используются и не затрагиваются.

<img width="1848" height="830" alt="shaders-prew" src="https://github.com/user-attachments/assets/30871712-168c-40ae-90b0-93eeed1cd508" />

*Слева — без шейдера, справа — пресет Sonkun.*

## Используемые версии

| Компонент | Версия | Источник |
|---|---|---|
| Пресеты Sonkun | **12-16-2026** (New Version Release) | [Тема Sonkun на форуме libretro](https://forums.libretro.com/t/new-sonkun-crt-guest-advanced-hd-presets-thread/39091) |
| Шейдеры guest.r (CRT Guest Advanced) | **2026-12-08 r1** (`crt-guest-advanced-2026-12-08-release1`) | [Тема guest.r на форуме libretro](https://forums.libretro.com/t/new-crt-shader-from-guest-crt-guest-advanced-updates/25444) |
| `crt-resswitch-glitch-koko`, `sgenpt-mix`, `uborder` (шейдер отражений рамки и две текстуры) | [libretro/slang-shaders](https://github.com/libretro/slang-shaders), коммит `3f4b8a3` (2026-12-13) | [Репозиторий](https://github.com/libretro/slang-shaders) |

> Все права на пресеты принадлежат **Sonkun**, на шейдеры CRT Guest Advanced — **guest.r**, на uborder, `crt-resswitch-glitch-koko` и `sgenpt-mix` — их авторам. В этом репозитории изменены только пути внутри `.slangp` и добавлены наборы для RetroBat. Лицензии оригинальных шейдеров см. в их источниках.

## Что изменено относительно оригинала

- В пресетах Sonkun пути переписаны с `crt/...`, `dithering/...`, `bezel/...` на `crtC/...`, поэтому они не зависят от одноимённых папок RetroBat/RetroArch.
- В `crtC` лежит минимум, нужный пресетам: 43 файла (32 из релиза guest.r 2026-12-08, остальные из libretro/slang-shaders и `.inc`-включения uborder).
- Пресеты и шейдеры не менялись по содержимому, только пути.
- Добавлены 9 наборов шейдеров RetroBat с автоподбором пресета по системе.

## Состав

```
emulators/retroarch/shaders/shaders_slang/
├─ sonkunC/
│  ├─ standard-presets/   432 пресета (shadow-mask / slot-mask / aperture-grille × curved / flat × 1080p / 1440p / 4k)
│  └─ uborder-presets/    216 пресетов с рамкой и отражениями (× 1080p / 1440p / 4k)
└─ crtC/                  шейдеры guest.r + koko + sgenpt-mix + uborder (43 файла)

system/shaders/configs/
├─ sonkun 1080p auto / sonkun 1080p auto + curved / sonkun 1080p auto + uborder
├─ sonkun 1440p auto / sonkun 1440p auto + curved / sonkun 1440p auto + uborder
└─ sonkun 4K auto    / sonkun 4K auto + curved    / sonkun 4K auto + uborder
```

## Установка

1. Если ставили прошлую версию — удалите `shaders_slang\sonkunC` и `shaders_slang\crtC`.
2. Распакуйте архив в корень RetroBat: папки `emulators\` и `system\` сольются с существующими.
3. В RetroBat: **Select → Доп. настройки системы/игры → Набор шейдеров** (*Shader set*) → выберите нужный набор.

Для пресетов используйте `Vulkan` (или `GLcore`) и «Output dynamic range» = Full (рекомендации Sonkun).

## Наборы шейдеров

Правила одинаковы во всех наборах, меняются только разрешение и вариант экрана:

| Пресет | Системы |
|---|---|
| **02 composite** (`default`) | по умолчанию: 8/16-бит консоли, компьютеры, 4-е поколение и старше |
| **04 s-video** | 5-е и 6-е поколение, CD-приставки: PlayStation 1/2, Saturn, N64/64DD, Dreamcast, GameCube, 3DO, их `-jp/hack`-варианты и др. |
| **05 rgb** | аркады: MAME, FBNeo, Neo Geo, CPS1–3, Naomi/Atomiswave, Model 1–3, Namco, System 32 и др.; портативки: Game Boy/Color/Advance, DS, Game Gear и др. |

Во всех наборах используется маска `slot-mask` и регион `u`. Для систем, которые запускаются в standalone-эмуляторе ares, добавлена строка `ares:` с тем же пресетом. Список систем и пресеты можно править вручную в `system\shaders\configs\<набор>\rendering-defaults.yml` (ключ — имя `<name>` системы из `es_systems.cfg`).

| Набор | Экран | Пресеты |
|---|---|---|
| `sonkun 1080p / 1440p / 4K auto` | плоский | `standard-presets/slot-mask/flat-screen/...` |
| `... auto + curved` | выпуклый | `standard-presets/slot-mask/curved-screen/...` |
| `... auto + uborder` | рамка с отражениями | `uborder-presets/slot-mask/...` |

## Наборы `+ uborder`

Для наборов `+ uborder` в RetroBat обязательно установите: <br/>
**Select → Доп. настройки системы/игры → Соотношение сторон = Полный (Full)** <br/>
иначе рамка будет втиснута в область с пропорциями игры, а картинка обрежется. Это требование Sonkun из заметок к релизу 12-16-2026. Integer scaling лучше выключить.


## Благодарности

- **Sonkun** — замечательные пресеты шейдеров.
- **guest.r** — шейдеры CRT Guest Advanced.
- Авторам `uborder`, `crt-resswitch-glitch-koko`, `sgenpt-mix`, команде libretro и RetroBat.
