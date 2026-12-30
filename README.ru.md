# Aqua Manager

[English](README.md) · **Русский** · [Скачать для Windows](https://github.com/trydov1k/Aqua-Manager/releases/latest/download/AquaManager.exe) · [Все версии](https://github.com/trydov1k/Aqua-Manager/releases)

Один аквариум, одна гуппи и **250 монет**. Можно сразу купить золотую рыбку и скалярию, но тогда до первой выплаты не останется денег на корм. С чего начнёте?

![Aqua Manager — стартовый аквариум в версии 1.1.1](docs/screenshots/aquarium.jpg)

Aqua Manager — игра про управление аквариумным бизнесом. Я сделал её на C# и Windows Forms как итоговый проект по дисциплине «Основы программирования на C#».

## Как начать

Скачайте [AquaManager.exe](https://github.com/trydov1k/Aqua-Manager/releases/latest/download/AquaManager.exe) и запустите на Windows 10 или 11. Готовая сборка не требует отдельной установки .NET. Нажмите **F1**, чтобы открыть обучение.

## Рыбки и доход

Каждые **10 секунд** рыбки во всех аквариумах приносят монеты. Чем дороже рыбка, тем больше она приносит и тем быстрее проголодается.

| Вид | Цена | Монет за 10 секунд |
| --- | ---: | ---: |
| <img src="AquaManager/AquaManager.Presentation/Resources/Fish/Guppy.png" width="48" alt=""> Гуппи | 40 | 5 |
| <img src="AquaManager/AquaManager.Presentation/Resources/Fish/SwordsMan.png" width="48" alt=""> Меченосец | 70 | 8 |
| <img src="AquaManager/AquaManager.Presentation/Resources/Fish/Angelfish.png" width="48" alt=""> Скалярия | 100 | 12 |
| <img src="AquaManager/AquaManager.Presentation/Resources/Fish/Goldfish.png" width="48" alt=""> Золотая рыбка | 150 | 20 |

В каждом аквариуме помещается до шести рыбок. Кормление стоит **5 монет за рыбку**, смена воды — **30 монет**. В грязной воде рыбки голодают вдвое быстрее. Если чистота упадёт до нуля, погибнут все обитатели этого аквариума.

В магазине можно дать имена новым рыбкам и аквариумам. Заглядывайте и в старые аквариумы — пока вы смотрите на новый, остальные рыбки по-прежнему хотят есть.

Цифры приведены для [версии 1.1.1](https://github.com/trydov1k/Aqua-Manager/releases/tag/v1.1.1), показанной на скриншотах. В [текущих исходниках](AquaManager/AquaManager.Domain/Constants/GameConstants.cs) на старте даётся 150 монет, а доход начисляется каждые 20 секунд.

| Магазин рыбок | Обучение |
| :---: | :---: |
| ![Цены на рыбок и скорость голодания](docs/screenshots/shop.jpg) | ![Первый шаг обучения](docs/screenshots/tutorial.jpg) |

## Управление

| Клавиши | Действие |
| --- | --- |
| ← / → · A / D | Переключить аквариум |
| Q | Покормить всех в текущем аквариуме |
| E | Включить режим кормления |
| R | Включить режим удаления рыбок |
| 1–6 | Выбрать рыбку в активном режиме |
| F | Сменить воду |
| Пробел | Открыть магазин |
| Esc | Открыть меню |
| F1 | Повторить обучение |

В меню можно сохранить игру в отдельный слот, дать ему имя, загрузить сохранение или удалить его.

## Сборка и тесты

Для сборки из исходников нужны Windows и .NET 10 SDK. Выполните команды из корня репозитория.

```sh
dotnet build AquaManager/AquaManager.slnx
dotnet test AquaManager/AquaManager.Tests
dotnet run --project AquaManager/AquaManager.Presentation
```

- [AquaManager.Domain](AquaManager/AquaManager.Domain) — правила игры, расчёт дохода и сохранения в JSON.
- [AquaManager.Presentation](AquaManager/AquaManager.Presentation) — интерфейс Windows Forms, движение рыбок и управление.
- [AquaManager.Tests](AquaManager/AquaManager.Tests) — тесты игровой логики и моделей интерфейса на NUnit.

[Анализ предметной области](Analitic.md) · [План разработки](Plans.md)

Автор · [trydov1k](https://github.com/trydov1k)
