[English](README.md) | [Русский](README.ru.md)

# Dinohilation

***Проект не поддерживается. Возможны ошибки в работе игры.***

- **Тип:** командный проект (геймджем «Альтернативная История»)
- **Моя роль:** игрок (перемещение, выносливость), помощь с настройкой интерфейса, звуков и переходов между сценами
- **Стек технологий:** Unity 2022.3.20f1, Blender
- **Платформа:** Windows

## Описание

Игровое демо, созданное на геймджеме «Альтернативная история». В этой версии истории динозавры вымерли из-за извержения вулкана, но не все и не везде. Игрок — единственный, кто остался в живых из своего отряда. Ему нужно вызвать подмогу через радиовышку и эвакуироваться на вертолёте, отбиваясь от динозавров.

## Управление

- WASD – Перемещение
- Пробел – Прыжок
- Shift – Бег
- 1 – Основное оружие
- 2 – Дополнительное оружие
- E – Взаимодействие
- R – Перезарядка
- X – Использовать аптечку
- Левая кнопка мыши – Стрельба
- Правая кнопка мыши – Прицеливание

## Демо

<a href="https://youtu.be/ym_jI2ImCrU">
  <img src="img/watch-demo.svg" width="220" alt="Watch demo">
</a>

## Скриншоты

| ![Map](img/map.png) | ![Dinosaurs attack](img/dinosaurs.png) |
|---|---|
| Локация | Нападение динозавров |
| ![Radio tower](img/radio-tower.png) | ![Helicopter](img/helicopter.png) | 
| Радиовышка | Вертолёт |

## Над чем я работал

- **Игрок от первого лица:** перемещение (ходьба, бег, прыжок) и обзор мышью. Чувствительность мыши берётся из сохранённых настроек, а наличие земли под ногами определяется отдельной проверкой. При входе в конечную зону запускается экран победы.
- **Выносливость:** бег расходует выносливость, а когда игрок не бежит, она восстанавливается. Если выносливость закончилась, бег блокируется до её восстановления. Текущее значение показывается на индикаторе на экране.
- **Интерфейс, звуки и переходы между сценами:** помощь с настройкой.

## Ретроспектива

- **Прыжок:** Прыжок ощущается неестественно: подъём слишком резкий, а падение слишком быстрое. Причина в том, что вертикальное движение рассчитывается без накопления скорости. Для плавного прыжка стоило бы считать вертикальную скорость с учётом ускорения свободного падения.
- **Загрузка вступительного ролика:** Иногда при загрузке ролика на секунду видна сцена Unity. Вероятно, это можно исправить, показывая чёрный экран, пока видео не будет готово к воспроизведению.
- **Баланс выносливости:** Запас выносливости слишком велик, поэтому игрок может бегать слишком долго. Значения требуют подбора.

## Ассеты и благодарности

Проект некоммерческий. Права на сторонние материалы принадлежат их авторам.

- [WaterWorks – Simple water/ocean/river system for URP + reflection + refraction](https://assetstore.unity.com/packages/3d/environments/waterworks-simple-water-ocean-river-system-for-urp-reflection-re-206909) – GapperGames Studios
- [Flooded Grounds](https://assetstore.unity.com/packages/3d/environments/flooded-grounds-48529) – Sandro T
- [3D model of AK-74M](https://assetstore.unity.com/packages/3d/props/guns/3d-model-of-ak-74m-58358) – Sargis Ter-Grigoryan
- [Heliport Helipad helicopter Airport Airplane](https://sketchfab.com/3d-models/heliport-helipad-helicopter-airport-airplane-a3e49574ef3b4026985beef784c5e562) – Mehdi Shahsavan, [CC BY 4.0](http://creativecommons.org/licenses/by/4.0/)
- [Terminal (Free)](https://sketchfab.com/3d-models/terminal-free-2814841f1341478590b682987df57236) – NinKorr3D, [CC BY 4.0](http://creativecommons.org/licenses/by/4.0/)
- [Medkit_low](https://sketchfab.com/3d-models/medkit-low-d7ef295b68684fa39c1477b79879e890) – 3dmodelsst, [CC BY 4.0](http://creativecommons.org/licenses/by/4.0/)
- [Mi-8](https://sketchfab.com/3d-models/mi-8-5e5e57ef66994c6196a5f5d6b9f50403) – tiunov.se
- [FN 502 Tactical .22 LR](https://sketchfab.com/3d-models/fn-502-tactical-22-lr-5a76832978704be7950e3841be9ab1e4) – raimeiyonke, [CC BY 4.0](http://creativecommons.org/licenses/by/4.0/)
- [Tyranno](https://sketchfab.com/3d-models/tyranno-a54f6868a63e4c729556d387aa090a43) – seth the yutyrannus, [CC BY 4.0](http://creativecommons.org/licenses/by/4.0/)
- [RAPTOR](https://sketchfab.com/3d-models/raptor-8006437bad054736a2d4ba37515c2d8d) – seth the yutyrannus, [CC BY 4.0](http://creativecommons.org/licenses/by/4.0/)
- [Allosaurus skin 1](https://sketchfab.com/3d-models/allosaurus-skin-1-a119843e62b947d89d1f322a5e4120b5) – seth the yutyrannus, [CC BY 4.0](http://creativecommons.org/licenses/by/4.0/)
- Input System – Unity Technologies

Список ассетов может быть неполным.

Если вы автор какого-либо ассета и хотите уточнить указание авторства или удалить материал из сборки, свяжитесь со мной через Issues этого репозитория.

## Запуск

Скачайте архив из раздела Releases этого репозитория, распакуйте его и запустите исполняемый файл игры. Требуется компьютер с Windows.
