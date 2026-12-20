# Установка Комплекса‑19

1. Установи **Together MP 5.5.9** для Casualties Unknown. У хоста и гостей должна быть одна версия Together. Для старой 5.5.7 остаётся [релиз 2.3.40](https://github.com/rAmka220/TogetherRPComplex/releases/tag/v2.3.40).
2. В [Releases](https://github.com/rAmka220/TogetherRPComplex/releases/latest) найди обычный `Player.zip` (без `.ota` в имени). Сборки **Admin** в этом репозитории не распространяются; хост получает их отдельно.
3. Закрой игру и распакуй `BepInEx` из ZIP в папку игры. Основная DLL лежит в `BepInEx/plugins/Together`, а `K19PluginGuard.dll`, который не даёт Kotakasi Cheat Menu загрузиться вместе с Комплексом‑19, — в `BepInEx/patchers`. Существующие конфиги, карты и профили не заменяются.
4. Первый запуск нужен, чтобы сторож распаковал Collars и Confinements в `BepInEx/plugins/collarsunknown` и `BepInEx/plugins/confinementsunknown` (38 файлов); дай игре дойти до меню. В `BepInEx/LogOutput.log` появится `Collars and Confinements unpacked from the Kompleks-19 DLL`. Если папок нет, перезапусти игру один раз: Комплекс‑19 сам обновит `K19PluginGuard.dll` в `BepInEx/patchers` и попросит перезапуск. Gunsaw Genetics с 3.1.1 в Комплекс‑19 не входит; его старые файлы, распакованные Комплексом‑19, сторож удаляет сам. С 3.1.3 при первом запуске из DLL также распаковываются встроенные CUEmotes, GeneticRoulette, CasualtiesTogetherRangedWhisper, NewClothing и WEARandTEAR (в `BepInEx/config/RPComplex19/Mods`, данные NewClothing — в `BepInEx/plugins/NewClothing`); отдельно установленные в игре копии этих модов не подменяются.
5. Запусти игру. Хост выбирает РП-карту в меню **Комплекс‑19**, гости подключаются через Together. Копировать JSON карты гостям не нужно. Если РП‑мод выключен, в правом нижнем углу главного меню есть кнопка **RP**: она включает мод и перезапускает игру.

На хосте `rpcomplex Structure.ms2_9.json` запускает указанную карту, если её JSON уже лежит в `RPMaps`. Не переименовывай `Structure.ms2_9.json`: профили привязаны к имени карты. Пакеты обновления не меняют `RPMaps` и сохранения.

Для Collars и Confinements нужен **CUCoreLib** в `BepInEx/plugins` — он приходит вместе с Together и сам обновляется до актуальной версии. Если в логе есть жалоба на старый CUCoreLib, дай игре обновиться и запусти её снова.

В `.ota.zip` только основная DLL и манифест для обновления из игры. При переходе с версии без загрузочного компонента возьми `K19PluginGuard.dll` из обычного ZIP и скопируй его один раз при закрытой игре. С 2.3.46 DOOM Shareware встроен в DLL, а с 2.3.56 туда же встроено настоящее оформление Windows XP. Внешний набор XP и пользовательские WAD-файлы архивы не заменяют; своя папка `PC/XP` по-прежнему имеет приоритет.

[Назад](../README.md)
