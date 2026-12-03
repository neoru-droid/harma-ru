# HARMA - Русификатор

![Обложка русификатора HARMA](docs/screenshots/cover_wide.png)

Полный перевод текста (7 825 строк: карты, артефакты, статусы, события, диалоги, интерфейс, обучение и 147 достижений), родной кириллический шрифт `Alegreya HL` и 52 перерисованных пиксельных спрайта кнопок главного меню. Проверено на версии `0.7.2.9` (сборка Steam `26966361`).

Перевод сделан с помощью нейросети и проверен в игре. Найдёте опечатку или неточность - пишите в [Issues](https://github.com/neoru-droid/harma-ru/issues), поправлю.

## Скачать

**[Скачать русификатор v1.1 (0 .exe, ZIP)](https://github.com/neoru-droid/harma-ru/releases/latest)** · **VirusTotal:** [0/65](https://www.virustotal.com/gui/file/5cb0025403bb0fb1254abf47adf69a01a6c7c941da965e8cc986d14582983233) · [Все версии](https://github.com/neoru-droid/harma-ru/releases) · [Как установить](#установка) · [Руководство в Steam](https://steamcommunity.com/sharedfiles/filedetails/?id=3846639642)

Единый архив для Windows и Steam Deck / Linux без `.exe` (`HARMA-RU-Install.bat` + `install-steamdeck.sh`).

## Установка

### Windows (0 .exe)
1. Закройте игру и распакуйте `HARMA-RU-v1.1.zip` целиком в любую папку.
2. Запустите `HARMA-RU-Install.bat`, проверьте путь к папке Steam `HARMA` и нажмите **«Установить русификатор»**.
3. Для возврата оригинала откройте установщик снова и нажмите **«Вернуть оригинал»**.

### Steam Deck / Linux
1. Распакуйте все файлы архива в одну папку и выполните в терминале:
```bash
chmod +x install-steamdeck.sh
./install-steamdeck.sh
```
2. Для возврата оригинала: `./install-steamdeck.sh --uninstall`.

После установки папка игры выглядит так:

```text
HARMA/
  HARMA.exe
  HARMA_Data/
    StreamingAssets/aa/catalog.bin
    StreamingAssets/aa/StandaloneWindows64/
  ru_backup_orig/
```

## Что входит в перевод

- Все 4 таблицы локализации игры: 7 825 строк (карты, описания эффектов и тегов, артефакты, события, диалоги, интерфейс, подсказки обучения и 147 достижений).
- Глобальный кириллический шрифт `Alegreya HL`, встроенный в ресурсы игры без сломанных символов.
- Все 13 пиксельных кнопок главного меню перерисованы на русский во всех 4 состояниях (52 спрайта).
- Резервная копия оригинальных файлов создаётся автоматически при установке и откатывается в один клик.

## Скриншоты

| Главное меню | Бой и карты |
| :---: | :---: |
| ![Главное меню HARMA на русском](docs/screenshots/guide_1_main_menu.png) | ![Бой и карты HARMA на русском](docs/screenshots/guide_2_combat.png) |

| Выбор героя | Системные настройки |
| :---: | :---: |
| ![Выбор героя HARMA на русском](docs/screenshots/guide_3_charselect.png) | ![Системные настройки HARMA на русском](docs/screenshots/guide_4_settings.png) |

| Коллекция и архив | Слоты сохранений |
| :---: | :---: |
| ![Коллекция карт HARMA на русском](docs/screenshots/guide_5_collection.png) | ![Слоты сохранений HARMA на русском](docs/screenshots/guide_6_saves.png) |

## История обновлений

- `v1.0.0` - первый релиз под `v0.7.2.9` (сборка `26966361`): 7 825 переведённых строк, шрифт `Alegreya HL` и 52 пиксельных спрайта кнопок главного меню.

## Другие бесплатные русификаторы

- [Am I Nima](https://github.com/neoru-droid/am-i-nima-ru) · [Руководство в Steam](https://steamcommunity.com/sharedfiles/filedetails/?id=3847378430)
- [Rekindled: Cozy Tavern Life](https://github.com/neoru-droid/rekindled-ru)
- [The Magus Circle](https://github.com/neoru-droid/the-magus-circle-ru)
- [Playrooms](https://github.com/neoru-droid/playrooms-ru) · [Руководство в Steam](https://steamcommunity.com/sharedfiles/filedetails/?id=3844623165)
- [Deleted Wiki: Clean Up the Lost Files](https://github.com/neoru-droid/deleted-wiki-ru) · [Руководство в Steam](https://steamcommunity.com/sharedfiles/filedetails/?id=3842897222)
- [Frontier Tale](https://github.com/neoru-droid/frontier-tale-ru) · [Руководство в Steam](https://steamcommunity.com/sharedfiles/filedetails/?id=3840837132)
- [Zombies Aren't Real](https://github.com/neoru-droid/zombies-arent-real-ru) · [Руководство в Steam](https://steamcommunity.com/sharedfiles/filedetails/?id=3840725363)
- [We March as One](https://github.com/neoru-droid/we-march-as-one-ru) · [Руководство в Steam](https://steamcommunity.com/sharedfiles/filedetails/?id=3840161059)
