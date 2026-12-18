---
navigation:
  title: "термоядерной установки"
  icon: nautec:fusion_controller
  position: 8
  parent: deep_engineering/deep_engineering-index.md
item_ids:
  - nautec:fusion_controller
  - nautec:fusion_casing
  - nautec:aquamarine_structural_glass
  - nautec:laser_injector
  - nautec:fusion_collector
  - nautec:containment_coil
  - nautec:fusion_port
---

# <Color id="light_purple">Завод термоядерного синтеза</Color>

<Column alignItems="center" fullWidth={true}>
  <Row>
    <ItemImage id="fusion_controller" scale="2"/>
    <ItemImage id="laser_injector" scale="2"/>
    <ItemImage id="containment_coil" scale="2"/>
  </Row>
  Термоядерный завод генерирует энергию Forge (FE) для машин других модов из соленой воды и лазерных лучей. В его основе лежит культивированный призмариновый кристалл.
</Column>

Лазерные инжекторы стреляют в кристаллическое сердце, которое посылает плазменные лучи к двум термоядерным коллекторам. Ожидайте около 20 000 FE/t из небольшой камеры. Большая камера с полным набором катушек сдерживания может генерировать 300 000 FE/t или до 700 000 FE/t с кристаллами-спутниками в углах.

***

## <Color id="gold">Что ему нужно</Color>

* Вырастите культивированный призмариновый кристалл для сердца ([Выращивание кристаллов](crystal_cultivation.md)).
* Поставка лучей чистоты 2.0 или выше. При чистоте 3,0 выход основания составляет 50 FE на AP. А [Бактериальный топливный элемент](nautec:aquatic_biology/bacterial_fuel_cell.md) наивысшей чистоты (2,5) дает пять шестых этой суммы. Чтобы получить больше FE за AP, проведите лучи через другой кристалл, прежде чем они достигнут инжекторов. См. раздел «Запуск» для получения доходности выше 3,0.
* Стабильный запас соленой воды из [Глубоководные стоки](nautec:laser_chemistry/drain.md).
* Соберите детали, показанные ниже, и отложите Звезду Пустоты для контроллера. Проверьте рецепт изготовления каждой детали в JEI.

***

## <Color id="gold">Строим палату</Color>

Сосредоточьте кристалл в полой камере с квадратным полом. Оставьте для кристалла 6 блоков внутренней высоты и выберите внутреннюю ширину и глубину 3, 5, 7 или 9 блоков. Постройте стены, пол и потолок толщиной в один блок.

<GameScene zoom="2.5" background="#333333" interactive={true}>
  <Block id="nautec:fusion_casing" x="0" y="0" z="0"/>
  <Block id="nautec:fusion_casing" x="1" y="0" z="0"/>
  <Block id="nautec:fusion_casing" x="2" y="0" z="0"/>
  <Block id="nautec:fusion_casing" x="3" y="0" z="0"/>
  <Block id="nautec:fusion_casing" x="4" y="0" z="0"/>
  <Block id="nautec:fusion_casing" x="0" y="0" z="1"/>
  <Block id="nautec:aquamarine_structural_glass" x="1" y="0" z="1"/>
  <Block id="nautec:aquamarine_structural_glass" x="2" y="0" z="1"/>
  <Block id="nautec:aquamarine_structural_glass" x="3" y="0" z="1"/>
  <Block id="nautec:fusion_casing" x="4" y="0" z="1"/>
  <Block id="nautec:fusion_casing" x="0" y="0" z="2"/>
  <Block id="nautec:aquamarine_structural_glass" x="1" y="0" z="2"/>
  <Block id="nautec:fusion_collector" x="2" y="0" z="2"/>
  <Block id="nautec:aquamarine_structural_glass" x="3" y="0" z="2"/>
  <Block id="nautec:fusion_casing" x="4" y="0" z="2"/>
  <Block id="nautec:fusion_casing" x="0" y="0" z="3"/>
  <Block id="nautec:aquamarine_structural_glass" x="1" y="0" z="3"/>
  <Block id="nautec:aquamarine_structural_glass" x="2" y="0" z="3"/>
  <Block id="nautec:aquamarine_structural_glass" x="3" y="0" z="3"/>
  <Block id="nautec:fusion_casing" x="4" y="0" z="3"/>
  <Block id="nautec:fusion_casing" x="0" y="0" z="4"/>
  <Block id="nautec:fusion_casing" x="1" y="0" z="4"/>
  <Block id="nautec:fusion_casing" x="2" y="0" z="4"/>
  <Block id="nautec:fusion_casing" x="3" y="0" z="4"/>
  <Block id="nautec:fusion_casing" x="4" y="0" z="4"/>
  <Block id="nautec:fusion_casing" x="0" y="1" z="0"/>
  <Block id="nautec:aquamarine_structural_glass" x="1" y="1" z="0"/>
  <Block id="nautec:aquamarine_structural_glass" x="2" y="1" z="0"/>
  <Block id="nautec:aquamarine_structural_glass" x="3" y="1" z="0"/>
  <Block id="nautec:fusion_casing" x="4" y="1" z="0"/>
  <Block id="nautec:aquamarine_structural_glass" x="0" y="1" z="1"/>
  <Block id="nautec:aquamarine_structural_glass" x="0" y="1" z="2"/>
  <Block id="nautec:aquamarine_structural_glass" x="0" y="1" z="3"/>
  <Block id="nautec:fusion_casing" x="0" y="1" z="4"/>
  <Block id="nautec:fusion_casing" x="4" y="1" z="4"/>
  <Block id="nautec:fusion_casing" x="0" y="2" z="0"/>
  <Block id="nautec:containment_coil" x="1" y="2" z="0"/>
  <Block id="nautec:aquamarine_structural_glass" x="2" y="2" z="0"/>
  <Block id="nautec:containment_coil" x="3" y="2" z="0"/>
  <Block id="nautec:fusion_casing" x="4" y="2" z="0"/>
  <Block id="nautec:fusion_port" x="0" y="2" z="1"/>
  <Block id="nautec:aquamarine_structural_glass" x="0" y="2" z="2"/>
  <Block id="nautec:aquamarine_structural_glass" x="0" y="2" z="3"/>
  <Block id="nautec:fusion_casing" x="0" y="2" z="4"/>
  <Block id="nautec:fusion_casing" x="4" y="2" z="4"/>
  <Block id="nautec:fusion_casing" x="0" y="3" z="0"/>
  <Block id="nautec:aquamarine_structural_glass" x="1" y="3" z="0"/>
  <Block id="nautec:aquamarine_structural_glass" x="2" y="3" z="0"/>
  <Block id="nautec:aquamarine_structural_glass" x="3" y="3" z="0"/>
  <Block id="nautec:fusion_casing" x="4" y="3" z="0"/>
  <Block id="nautec:aquamarine_structural_glass" x="0" y="3" z="1"/>
  <Block id="nautec:aquamarine_structural_glass" x="0" y="3" z="2"/>
  <Block id="nautec:aquamarine_structural_glass" x="0" y="3" z="3"/>
  <Block id="nautec:fusion_casing" x="0" y="3" z="4"/>
  <Block id="nautec:fusion_casing" x="4" y="3" z="4"/>
  <Block id="nautec:fusion_casing" x="0" y="4" z="0"/>
  <Block id="nautec:aquamarine_structural_glass" x="1" y="4" z="0"/>
  <Block id="nautec:aquamarine_structural_glass" x="2" y="4" z="0"/>
  <Block id="nautec:aquamarine_structural_glass" x="3" y="4" z="0"/>
  <Block id="nautec:fusion_casing" x="4" y="4" z="0"/>
  <Block id="nautec:aquamarine_structural_glass" x="0" y="4" z="1"/>
  <Block id="nautec:laser_injector" x="0" y="4" z="2" p:facing="east"/>
  <Block id="nautec:laser_injector" x="4" y="4" z="2" p:facing="west"/>
  <Block id="nautec:aquamarine_structural_glass" x="0" y="4" z="3"/>
  <Block id="nautec:fusion_casing" x="0" y="4" z="4"/>
  <Block id="nautec:fusion_casing" x="4" y="4" z="4"/>
  <Block id="nautec:fusion_casing" x="0" y="5" z="0"/>
  <Block id="nautec:aquamarine_structural_glass" x="1" y="5" z="0"/>
  <Block id="nautec:fusion_controller" x="2" y="5" z="0" p:facing="north"/>
  <Block id="nautec:aquamarine_structural_glass" x="3" y="5" z="0"/>
  <Block id="nautec:fusion_casing" x="4" y="5" z="0"/>
  <Block id="nautec:aquamarine_structural_glass" x="0" y="5" z="1"/>
  <Block id="nautec:aquamarine_structural_glass" x="0" y="5" z="2"/>
  <Block id="nautec:aquamarine_structural_glass" x="0" y="5" z="3"/>
  <Block id="nautec:fusion_casing" x="0" y="5" z="4"/>
  <Block id="nautec:fusion_casing" x="4" y="5" z="4"/>
  <Block id="nautec:fusion_casing" x="0" y="6" z="0"/>
  <Block id="nautec:aquamarine_structural_glass" x="1" y="6" z="0"/>
  <Block id="nautec:aquamarine_structural_glass" x="2" y="6" z="0"/>
  <Block id="nautec:aquamarine_structural_glass" x="3" y="6" z="0"/>
  <Block id="nautec:fusion_casing" x="4" y="6" z="0"/>
  <Block id="nautec:aquamarine_structural_glass" x="0" y="6" z="1"/>
  <Block id="nautec:aquamarine_structural_glass" x="0" y="6" z="2"/>
  <Block id="nautec:aquamarine_structural_glass" x="0" y="6" z="3"/>
  <Block id="nautec:fusion_casing" x="0" y="6" z="4"/>
  <Block id="nautec:fusion_casing" x="4" y="6" z="4"/>
  <Block id="nautec:fusion_casing" x="0" y="7" z="0"/>
  <Block id="nautec:fusion_casing" x="1" y="7" z="0"/>
  <Block id="nautec:fusion_casing" x="2" y="7" z="0"/>
  <Block id="nautec:fusion_casing" x="3" y="7" z="0"/>
  <Block id="nautec:fusion_casing" x="4" y="7" z="0"/>
  <Block id="nautec:fusion_casing" x="0" y="7" z="1"/>
  <Block id="nautec:fusion_casing" x="4" y="7" z="1"/>
  <Block id="nautec:fusion_casing" x="0" y="7" z="2"/>
  <Block id="nautec:fusion_collector" x="2" y="7" z="2"/>
  <Block id="nautec:fusion_casing" x="4" y="7" z="2"/>
  <Block id="nautec:fusion_casing" x="0" y="7" z="3"/>
  <Block id="nautec:fusion_casing" x="4" y="7" z="3"/>
  <Block id="nautec:fusion_casing" x="0" y="7" z="4"/>
  <Block id="nautec:fusion_casing" x="1" y="7" z="4"/>
  <Block id="nautec:fusion_casing" x="2" y="7" z="4"/>
  <Block id="nautec:fusion_casing" x="3" y="7" z="4"/>
  <Block id="nautec:fusion_casing" x="4" y="7" z="4"/>
  <BoxAnnotation min="2 1 2" max="3 7 3" color="#52e8ff" thickness="0.6">
    Здесь стоит культивированный призмариновый кристалл, заполняющий комнату от пола до потолка.
  </BoxAnnotation>
  <BlockAnnotation x="2" y="5" z="0" color="#ffd86b">
    Контроллер Fusion, в боковой стене, обращенной наружу.
  </BlockAnnotation>
  <BlockAnnotation x="0" y="4" z="2" color="#52e8ff">
    Лазерный инжектор, расположенный в середине боковой стены на высоте кристаллического ядра, направлен на него.
  </BlockAnnotation>
  <BlockAnnotation x="2" y="0" z="2" color="#b8a6ff">
    Коллектор термоядерного синтеза, посередине этажа. Другой идет посередине потолка.
  </BlockAnnotation>
  <BlockAnnotation x="1" y="2" z="0" color="#ffd86b">
    Защитная катушка в любом месте стены, пола или потолка.
  </BlockAnnotation>
  <BlockAnnotation x="0" y="2" z="1" color="#8cc4f2">
    Порт Fusion в любом месте стены, пола или потолка.
  </BlockAnnotation>
  <IsometricCamera yaw="135" pitch="25"/>
</GameScene>

В сцене отсутствуют две стены и потолок, поэтому вы можете видеть внутри.

* <ItemLink id="fusion_casing"/> идет по каждому краю коробки.
* Остальные стены, пол и потолок могут быть <ItemLink id="aquamarine_structural_glass"/>, корпусом Fusion, катушками сдерживания или портами Fusion. Стекло позволяет смотреть плазму.
* Знак <ItemLink id="fusion_collector"/> проходит посередине потолка, а другой — посередине пола, на уровне кристалла.
* <ItemLink id="laser_injector"/> идет посередине любой боковой стены, на уровне ядра кристалла (четвертый блок от его основания). Поместите его, глядя в камеру, так, чтобы он был направлен на кристалл. Вмещается до четырех, по одному на стену.
* Установите <ItemLink id="fusion_controller"/> на боковой стене подальше от краев, лицом наружу. Кристалл должен находиться на расстоянии от 2 до 5 блоков позади него.
* Оставьте внутреннюю часть пустой, за исключением кристалла и кристаллов-спутников в его углах (см. Кристаллы-спутники ниже). Воздух и вода в порядке, поэтому завод можно построить под водой.

Щелкните правой кнопкой мыши контроллер или любой порт Fusion, чтобы открыть экран. Если камера не образуется, проверьте нижнюю линию на предмет первой части, которую нужно исправить.

***

## <Color id="gold">Бег</Color>

1. **Топливо.** Подайте соленую воду в контроллер или <ItemLink id="fusion_port"/>. Они не требуют ничего другого.
2. **Зажигание.** Снаружи установки направьте луч через заднюю часть каждой используемой вами форсунки. Холодная установка сохраняет свои первые 5 000 000 AP в виде тепла. Следите за левой полосой на экране. Нагрев занимает около 40 секунд при 6000 АП/т или несколько минут при небольшом запасе.
3. **Мощность.** Как только шкала тепла заполнится, растение будет генерировать 50 FE за AP при чистоте 3.0 или 40 FE за AP при чистоте 2.4. При чистоте выше 3,0 каждая дополнительная точка снижает выход. По сравнению с чистотой 3.0 вы получите примерно в 1,35 раза больше FE за AP при чистоте 6, в 1,55 раза при 9 и в 1,69 раза при 12. Более чистые лучи см. в [Катализатор бактериального обогащения](bacterial_enrichment_catalyst.md).
4. **Сожгите.** Каждый mB соленой воды производит 2000 FE. При 300 000 FE/t позвольте 150 mB соленой воды за тик, что является результатом шести глубоководных стоков.
5. **Выход.** Контроллер и каждый порт Fusion вводят FE в любой кабель или устройство, соприкасающееся с ними.

Если вы потеряете топливо или мощность луча, полностью нагретая установка остынет за 20 секунд. Перезапустите компьютер раньше, и вам останется только заменить отсутствующий источник тепла.

***

## <Color id="gold">Потолок вывода</Color>

Когда на экране отображается **На потолке**, вы достигли предела мощности камеры. Более сильный луч не будет генерировать больше FE, пока вы не увеличите этот предел.

| Внутри | Потолок |
|---|---|
| 3 x 3 | 20,000 FE/t |
| 5 x 5 | 50,000 FE/t |
| 7 x 7 | 100,000 FE/t |
| 9 x 9 | 200,000 FE/t |

Каждый <ItemLink id="containment_coil"/> в оболочке добавляет 4000 FE/t, всего до 300 000 FE/t. Камера 9 x 9 достигает этого показателя с 25 катушками и 6000 AP/т для лучей чистоты 3.0.

***

## <Color id="gold">Чистота сердца</Color>

Собственная чистота сердца повышает потолок камеры и максимальную производительность на 10% за единицу выше 3,0. Сердце чистоты 6 добавляет 30%. Обогащенное сердце чистоты 12 добавляет 90%.

Кристалл в сформировавшемся растении не может быть обогащен. Используйте [Катализатор бактериального обогащения](bacterial_enrichment_catalyst.md) снаружи, затем возьмите кристалл гаечным ключом и установите его как сердце.

***

## <Color id="gold">Спутниковые кристаллы</Color>

В камере размером 7 x 7 или 9 x 9 достаточно места для большего количества кристаллов. Поместите культивированный призмариновый кристалл в каждый из четырех внутренних углов, стоя на полу и дотягиваясь до потолка так же, как сердце. Каждый кристалл-спутник:

* добавляет 100 000 FE/t к потолку и увеличивает лимит в 300 000 FE/t на ту же величину
* добавляет 10 FE к тому, что дает каждая введенная точка доступа, поэтому 50 становится 60 с одним спутником и 90 со всеми четырьмя

<GameScene zoom="2.5" background="#333333" interactive={true}>
  <ImportStructure src="fusion_plant_satellites.nbt" />
  <IsometricCamera yaw="225" pitch="30" />
  <BoxAnnotation min="3.97 0.97 3.97" max="5.03 7.03 5.03" color="#52e8ff" thickness="0.06" alwaysOnTop={true}>
    **Сердце.** Здесь, от пола до потолка, стоит культивированный призмариновый кристалл, вокруг которого построен завод.
  </BoxAnnotation>
  <BoxAnnotation min="0.97 0.97 0.97" max="2.03 7.03 2.03" color="#ff6ec7" thickness="0.06" alwaysOnTop={true}>
    **Спутниковый кристалл.** Здесь, от пола до потолка, стоит культивированный призмариновый кристалл.
  </BoxAnnotation>
  <BoxAnnotation min="6.97 0.97 0.97" max="8.03 7.03 2.03" color="#ff6ec7" thickness="0.06" alwaysOnTop={true}>
    **Спутниковый кристалл.** Здесь, от пола до потолка, стоит культивированный призмариновый кристалл.
  </BoxAnnotation>
  <BoxAnnotation min="0.97 0.97 6.97" max="2.03 7.03 8.03" color="#ff6ec7" thickness="0.06" alwaysOnTop={true}>
    **Спутниковый кристалл.** Здесь, от пола до потолка, стоит культивированный призмариновый кристалл.
  </BoxAnnotation>
  <BoxAnnotation min="6.97 0.97 6.97" max="8.03 7.03 8.03" color="#ff6ec7" thickness="0.06" alwaysOnTop={true}>
    **Спутниковый кристалл.** Здесь, от пола до потолка, стоит культивированный призмариновый кристалл.
  </BoxAnnotation>
  <BoxAnnotation min="3.97 4.97 -0.03" max="5.03 6.03 1.03" color="#ffd86b" thickness="0.06" alwaysOnTop={true}>
    **Контроллер Fusion.** На боковой стенке, вдали от краев, лицом наружу.
  </BoxAnnotation>
  <BoxAnnotation min="3.97 3.97 -0.03" max="5.03 5.03 1.03" color="#52e8ff" thickness="0.06" alwaysOnTop={true}>
    **Лазерный инжектор.** В середине боковой стены, на уровне кристаллического ядра, направлен на него. У этого растения по одному на каждой стене.
  </BoxAnnotation>
  <BoxAnnotation min="3.97 -0.03 3.97" max="5.03 1.03 5.03" color="#b8a6ff" thickness="0.06" alwaysOnTop={true}>
    **Коллектор термоядерного синтеза**. Посередине пола и еще один посередине потолка.
  </BoxAnnotation>
  <BoxAnnotation min="7.97 1.97 0.97" max="9.03 3.03 2.03" color="#ffb74d" thickness="0.06" alwaysOnTop={true}>
    **Змеевик сдерживания.** У восточной стены их два ряда. Каждый добавляет 4000 FE/t к потолку.
  </BoxAnnotation>
  <BoxAnnotation min="-0.03 1.97 3.97" max="1.03 3.03 5.03" color="#8cc4f2" thickness="0.06" alwaysOnTop={true}>
    **Порт Fusion.** Берет соленую воду и выдает FE, как контроллер.
  </BoxAnnotation>
</GameScene>

Эта установка размером 7 x 7 использует 88 термоядерных кожухов по краям, 244 структурных стекла Aquarine, 14 защитных катушек, 4 лазерных инжектора, 2 термоядерных коллектора, порт термоядерного синтеза и контроллер. Это 354 блока плюс сердце и четыре спутника. Цветные маркеры показывают, где разместить пять кристаллов.

| Спутники | Большая часть продукции | FE за точку доступа | AP/t чистоты 3.0, чтобы достичь этого |
|---|---|---|---|
| 0 | 300,000 FE/t | 50 | 6,000 |
| 1 | 400,000 FE/t | 60 | 6,667 |
| 2 | 500,000 FE/t | 70 | 7,143 |
| 3 | 600,000 FE/t | 80 | 7,500 |
| 4 | 700,000 FE/t | 90 | 7,778 |

Вырастите каждый спутник в подставке с 10 000 000 AP (см. [Выращивание кристаллов](crystal_cultivation.md)). Проверьте строку «Спутники» на экране растения после их размещения. Если спутник находится за пределами четырех внутренних углов, камера не образуется. За 700 000 FE/t обеспечьте 350 mB соленой воды за тик — результат 14 глубоководных стоков.

<Color id="gold">Совет</Color>: [Преобразователь энергии](nautec:laser_chemistry/energy_converter.md) может преобразовать часть FE растения обратно в AP для питания его инжекторов. Конвертерные лучи имеют нулевую чистоту, поэтому сначала пропустите их через другой призмариновый кристалл, чтобы довести их до чистоты.
