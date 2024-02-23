**Loot Overhaul** - Это модуль для **SDM Engine**, но он может существовать отдельно. Мод позволяет создавать новые условия добычи и так же добавлять кастомный лут.
***

## Создание файлов
Если у вас не создались папки, то создайте файл `myfile.snbt` по пути `config/SDMEngine/LootOverhaul/condition/`, а дальше мод сам отсортирует в зависимости от условия которое вы указали.

## Создания условий
Вся настройка происходит в папке `config/SDMEngine/LootOverhaul/condition/`.
После создания файлов и захода в мир у Вас в `config/SDMEngine/LootOverhaul/condition/` появятся папки:
* block
* entity
* chest
* fishing
* table

В них будут находиться двойники Ваших созданных файлов. Вам нужно будет удалить оригинальные файлы и продолжить создавать новые условия в папках с конкретным типом.
Расширение файлов должно быть **`snbt`** [Создание условий](https://github.com/SagaDeoMissTeam/SDM-Egnie-Loot-Overhaul/wiki/RU-Structure)

## Config файл
Конфиг находится по пути `config/SDMEngine/LootOverhaul/config/`.

В них можно настроить историю и т.д.