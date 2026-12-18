---
navigation:
  title: "Промышленный биореактор"
  icon: nautec:industrial_bio_reactor
  position: 12
  parent: aquatic_biology/aquatic_biology-index.md
item_ids:
  - nautec:industrial_bio_reactor
---

# <Color id="light_purple">Промышленный биореактор</Color>

<Column alignItems="center" fullWidth={true}>
  <ItemImage id="industrial_bio_reactor" scale="2"/>
  Реактор 5 на 5 на 4, в котором работают девять колоний с четырьмя слотами для улучшений.
</Column>

Промышленная модель имеет 9 слотов колоний, каждый со своей собственной производительностью, плюс 3 слота для питательных веществ и 4 слота для улучшений. Он разделяет базовую скорость [Биореактор](bio_reactor.md) и [формула производства](production_rates.md). Применяются те же [кормление](colony_feeding.md), старение, распад и [обновления](reactor_upgrades.md).

***

## <Color id="gold">Строим</Color>

Четыре слоя, каждый 5 на 5:

* Слой 1 (внизу): Темные призмариновые колонны в четырех углах, полированный призмарин повсюду.
* Слои 2 и 3: Темные призмариновые колонны по углам и щиты сдерживания бактерий по краям, при этом середина 3 на 3 остается пустой. Промышленный биореактор занимает место среднего щита одной стены второго слоя.
* Слой 4 (крыша): Темные призмариновые колонны по углам, блоки из аквариумной стали повсюду.

<GameScene zoom="3" background="#333333" interactive={true}>
  <Block id="nautec:dark_prismarine_pillar" x="0" y="0" z="0"/>
  <Block id="nautec:polished_prismarine" x="1" y="0" z="0"/>
  <Block id="nautec:polished_prismarine" x="2" y="0" z="0"/>
  <Block id="nautec:polished_prismarine" x="3" y="0" z="0"/>
  <Block id="nautec:dark_prismarine_pillar" x="4" y="0" z="0"/>
  <Block id="nautec:polished_prismarine" x="0" y="0" z="1"/>
  <Block id="nautec:polished_prismarine" x="1" y="0" z="1"/>
  <Block id="nautec:polished_prismarine" x="2" y="0" z="1"/>
  <Block id="nautec:polished_prismarine" x="3" y="0" z="1"/>
  <Block id="nautec:polished_prismarine" x="4" y="0" z="1"/>
  <Block id="nautec:polished_prismarine" x="0" y="0" z="2"/>
  <Block id="nautec:polished_prismarine" x="1" y="0" z="2"/>
  <Block id="nautec:polished_prismarine" x="2" y="0" z="2"/>
  <Block id="nautec:polished_prismarine" x="3" y="0" z="2"/>
  <Block id="nautec:polished_prismarine" x="4" y="0" z="2"/>
  <Block id="nautec:polished_prismarine" x="0" y="0" z="3"/>
  <Block id="nautec:polished_prismarine" x="1" y="0" z="3"/>
  <Block id="nautec:polished_prismarine" x="2" y="0" z="3"/>
  <Block id="nautec:polished_prismarine" x="3" y="0" z="3"/>
  <Block id="nautec:polished_prismarine" x="4" y="0" z="3"/>
  <Block id="nautec:dark_prismarine_pillar" x="0" y="0" z="4"/>
  <Block id="nautec:polished_prismarine" x="1" y="0" z="4"/>
  <Block id="nautec:polished_prismarine" x="2" y="0" z="4"/>
  <Block id="nautec:polished_prismarine" x="3" y="0" z="4"/>
  <Block id="nautec:dark_prismarine_pillar" x="4" y="0" z="4"/>
  <Block id="nautec:dark_prismarine_pillar" x="0" y="1" z="0"/>
  <Block id="nautec:bacterial_containment_shield" x="1" y="1" z="0"/>
  <Block id="nautec:industrial_bio_reactor" x="2" y="1" z="0"/>
  <Block id="nautec:bacterial_containment_shield" x="3" y="1" z="0"/>
  <Block id="nautec:dark_prismarine_pillar" x="4" y="1" z="0"/>
  <Block id="nautec:bacterial_containment_shield" x="0" y="1" z="1"/>
  <Block id="nautec:bacterial_containment_shield" x="4" y="1" z="1"/>
  <Block id="nautec:bacterial_containment_shield" x="0" y="1" z="2"/>
  <Block id="nautec:bacterial_containment_shield" x="4" y="1" z="2"/>
  <Block id="nautec:bacterial_containment_shield" x="0" y="1" z="3"/>
  <Block id="nautec:bacterial_containment_shield" x="4" y="1" z="3"/>
  <Block id="nautec:dark_prismarine_pillar" x="0" y="1" z="4"/>
  <Block id="nautec:bacterial_containment_shield" x="1" y="1" z="4"/>
  <Block id="nautec:bacterial_containment_shield" x="2" y="1" z="4"/>
  <Block id="nautec:bacterial_containment_shield" x="3" y="1" z="4"/>
  <Block id="nautec:dark_prismarine_pillar" x="4" y="1" z="4"/>
  <Block id="nautec:dark_prismarine_pillar" x="0" y="2" z="0"/>
  <Block id="nautec:bacterial_containment_shield" x="1" y="2" z="0"/>
  <Block id="nautec:bacterial_containment_shield" x="2" y="2" z="0"/>
  <Block id="nautec:bacterial_containment_shield" x="3" y="2" z="0"/>
  <Block id="nautec:dark_prismarine_pillar" x="4" y="2" z="0"/>
  <Block id="nautec:bacterial_containment_shield" x="0" y="2" z="1"/>
  <Block id="nautec:bacterial_containment_shield" x="4" y="2" z="1"/>
  <Block id="nautec:bacterial_containment_shield" x="0" y="2" z="2"/>
  <Block id="nautec:bacterial_containment_shield" x="4" y="2" z="2"/>
  <Block id="nautec:bacterial_containment_shield" x="0" y="2" z="3"/>
  <Block id="nautec:bacterial_containment_shield" x="4" y="2" z="3"/>
  <Block id="nautec:dark_prismarine_pillar" x="0" y="2" z="4"/>
  <Block id="nautec:bacterial_containment_shield" x="1" y="2" z="4"/>
  <Block id="nautec:bacterial_containment_shield" x="2" y="2" z="4"/>
  <Block id="nautec:bacterial_containment_shield" x="3" y="2" z="4"/>
  <Block id="nautec:dark_prismarine_pillar" x="4" y="2" z="4"/>
  <Block id="nautec:dark_prismarine_pillar" x="0" y="3" z="0"/>
  <Block id="nautec:aquarine_steel_block" x="1" y="3" z="0"/>
  <Block id="nautec:aquarine_steel_block" x="2" y="3" z="0"/>
  <Block id="nautec:aquarine_steel_block" x="3" y="3" z="0"/>
  <Block id="nautec:dark_prismarine_pillar" x="4" y="3" z="0"/>
  <Block id="nautec:aquarine_steel_block" x="0" y="3" z="1"/>
  <Block id="nautec:aquarine_steel_block" x="1" y="3" z="1"/>
  <Block id="nautec:aquarine_steel_block" x="2" y="3" z="1"/>
  <Block id="nautec:aquarine_steel_block" x="3" y="3" z="1"/>
  <Block id="nautec:aquarine_steel_block" x="4" y="3" z="1"/>
  <Block id="nautec:aquarine_steel_block" x="0" y="3" z="2"/>
  <Block id="nautec:aquarine_steel_block" x="1" y="3" z="2"/>
  <Block id="nautec:aquarine_steel_block" x="2" y="3" z="2"/>
  <Block id="nautec:aquarine_steel_block" x="3" y="3" z="2"/>
  <Block id="nautec:aquarine_steel_block" x="4" y="3" z="2"/>
  <Block id="nautec:aquarine_steel_block" x="0" y="3" z="3"/>
  <Block id="nautec:aquarine_steel_block" x="1" y="3" z="3"/>
  <Block id="nautec:aquarine_steel_block" x="2" y="3" z="3"/>
  <Block id="nautec:aquarine_steel_block" x="3" y="3" z="3"/>
  <Block id="nautec:aquarine_steel_block" x="4" y="3" z="3"/>
  <Block id="nautec:dark_prismarine_pillar" x="0" y="3" z="4"/>
  <Block id="nautec:aquarine_steel_block" x="1" y="3" z="4"/>
  <Block id="nautec:aquarine_steel_block" x="2" y="3" z="4"/>
  <Block id="nautec:aquarine_steel_block" x="3" y="3" z="4"/>
  <Block id="nautec:dark_prismarine_pillar" x="4" y="3" z="4"/>
  <IsometricCamera yaw="225" pitch="30"/>
</GameScene>

Установите реакторный блок посередине любой стены, к которой вы хотите повернуться. В сцене используется северная стена. Оставьте камеру 3 на 3 на 2 пустой и сухой. На этом виде показана камера со снятой крышей.

<GameScene zoom="3" background="#333333" interactive={true}>
  <Block id="nautec:dark_prismarine_pillar" x="0" y="0" z="0"/>
  <Block id="nautec:polished_prismarine" x="1" y="0" z="0"/>
  <Block id="nautec:polished_prismarine" x="2" y="0" z="0"/>
  <Block id="nautec:polished_prismarine" x="3" y="0" z="0"/>
  <Block id="nautec:dark_prismarine_pillar" x="4" y="0" z="0"/>
  <Block id="nautec:polished_prismarine" x="0" y="0" z="1"/>
  <Block id="nautec:polished_prismarine" x="1" y="0" z="1"/>
  <Block id="nautec:polished_prismarine" x="2" y="0" z="1"/>
  <Block id="nautec:polished_prismarine" x="3" y="0" z="1"/>
  <Block id="nautec:polished_prismarine" x="4" y="0" z="1"/>
  <Block id="nautec:polished_prismarine" x="0" y="0" z="2"/>
  <Block id="nautec:polished_prismarine" x="1" y="0" z="2"/>
  <Block id="nautec:polished_prismarine" x="2" y="0" z="2"/>
  <Block id="nautec:polished_prismarine" x="3" y="0" z="2"/>
  <Block id="nautec:polished_prismarine" x="4" y="0" z="2"/>
  <Block id="nautec:polished_prismarine" x="0" y="0" z="3"/>
  <Block id="nautec:polished_prismarine" x="1" y="0" z="3"/>
  <Block id="nautec:polished_prismarine" x="2" y="0" z="3"/>
  <Block id="nautec:polished_prismarine" x="3" y="0" z="3"/>
  <Block id="nautec:polished_prismarine" x="4" y="0" z="3"/>
  <Block id="nautec:dark_prismarine_pillar" x="0" y="0" z="4"/>
  <Block id="nautec:polished_prismarine" x="1" y="0" z="4"/>
  <Block id="nautec:polished_prismarine" x="2" y="0" z="4"/>
  <Block id="nautec:polished_prismarine" x="3" y="0" z="4"/>
  <Block id="nautec:dark_prismarine_pillar" x="4" y="0" z="4"/>
  <Block id="nautec:dark_prismarine_pillar" x="0" y="1" z="0"/>
  <Block id="nautec:bacterial_containment_shield" x="1" y="1" z="0"/>
  <Block id="nautec:industrial_bio_reactor" x="2" y="1" z="0"/>
  <Block id="nautec:bacterial_containment_shield" x="3" y="1" z="0"/>
  <Block id="nautec:dark_prismarine_pillar" x="4" y="1" z="0"/>
  <Block id="nautec:bacterial_containment_shield" x="0" y="1" z="1"/>
  <Block id="nautec:bacterial_containment_shield" x="4" y="1" z="1"/>
  <Block id="nautec:bacterial_containment_shield" x="0" y="1" z="2"/>
  <Block id="nautec:bacterial_containment_shield" x="4" y="1" z="2"/>
  <Block id="nautec:bacterial_containment_shield" x="0" y="1" z="3"/>
  <Block id="nautec:bacterial_containment_shield" x="4" y="1" z="3"/>
  <Block id="nautec:dark_prismarine_pillar" x="0" y="1" z="4"/>
  <Block id="nautec:bacterial_containment_shield" x="1" y="1" z="4"/>
  <Block id="nautec:bacterial_containment_shield" x="2" y="1" z="4"/>
  <Block id="nautec:bacterial_containment_shield" x="3" y="1" z="4"/>
  <Block id="nautec:dark_prismarine_pillar" x="4" y="1" z="4"/>
  <Block id="nautec:dark_prismarine_pillar" x="0" y="2" z="0"/>
  <Block id="nautec:bacterial_containment_shield" x="1" y="2" z="0"/>
  <Block id="nautec:bacterial_containment_shield" x="2" y="2" z="0"/>
  <Block id="nautec:bacterial_containment_shield" x="3" y="2" z="0"/>
  <Block id="nautec:dark_prismarine_pillar" x="4" y="2" z="0"/>
  <Block id="nautec:bacterial_containment_shield" x="0" y="2" z="1"/>
  <Block id="nautec:bacterial_containment_shield" x="4" y="2" z="1"/>
  <Block id="nautec:bacterial_containment_shield" x="0" y="2" z="2"/>
  <Block id="nautec:bacterial_containment_shield" x="4" y="2" z="2"/>
  <Block id="nautec:bacterial_containment_shield" x="0" y="2" z="3"/>
  <Block id="nautec:bacterial_containment_shield" x="4" y="2" z="3"/>
  <Block id="nautec:dark_prismarine_pillar" x="0" y="2" z="4"/>
  <Block id="nautec:bacterial_containment_shield" x="1" y="2" z="4"/>
  <Block id="nautec:bacterial_containment_shield" x="2" y="2" z="4"/>
  <Block id="nautec:bacterial_containment_shield" x="3" y="2" z="4"/>
  <Block id="nautec:dark_prismarine_pillar" x="4" y="2" z="4"/>
  <IsometricCamera yaw="225" pitch="30"/>
</GameScene>

Щелкните правой кнопкой мыши контроллер со знаком <ItemLink id="aquarine_steel_wrench"/> в режиме вращения, не подкрадываясь. Если реактор не образуется, проверьте в чате неправильный блок, его положение и что там должно быть. Поломка любой детали приведет к демонтажу реактора.

Чтобы открыть экран, щелкните правой кнопкой мыши любой блок образовавшегося реактора без гаечного ключа в руке.

***

## <Color id="gold">Сила</Color>

Поставьте 100 AP для реактора плюс 50 AP за каждый занятый слот колонии. Это 150 AP за одного или 550 AP за девять без учета обновлений. Если мощность падает ниже минимума, все колонии останавливаются и теряют прогресс. Дополнительная мощность ускоряет производство.

Используйте гаечный ключ на стальном блоке Aquarine на крыше, чтобы открыть люк. Нажмите еще раз, чтобы закрыть его. Сначала выключите режим «Стороны предмета». Направьте луч вниз через любой открытый люк. Открытый на ребре люк также может принимать балку через внешнюю грань. Реактор объединяет эту мощность с лучами, проходящими через переднюю часть контроллера.

Один водный катализатор не даст столько энергии. [Преобразователь энергии](nautec:laser_chemistry/energy_converter.md) без улучшений отправляет до 150 AP за тик, поэтому четыре из них на четырех люках покрывают девять колоний без улучшений. Балки также можно объединить в <ItemLink id="laser_junction"/> до того, как они достигнут люка.

***

## <Color id="gold">Экран</Color>

* Сетка 3 на 3 слева содержит колонии. Полоса питательных веществ каждой колонии находится справа. Полоса под колонией показывает прогресс производства.
* Сетка 3 на 3 справа содержит выходные данные: один слот на каждую колонию в том же порядке.
* В нижнем ряду расположены три слота для питательных веществ слева и четыре слота для улучшений справа.
* Стрелка посередине показывает средний прогресс. Наведите указатель мыши на него, чтобы увидеть поступающую мощность в соответствии с необходимой мощностью и то, что делают обновления.

Запасите до трех питательных веществ для девяти колоний. Штаммы, которые разделяют пищу, могут питаться из одной стопки. См. [Кормление колоний](colony_feeding.md).

***

## <Color id="gold">Автоматизация</Color>

* Вы можете соединить трубы в любом месте снаружи реактора. Загружайте питательные вещества и улучшения, используя бункер на крыше или направляя его в стену. Для сбора продукции поместите бункеры под пол.
* Используйте [Боковая конфигурация](nautec:getting_started/utilities.md) на вкладке справа от экрана реактора или используйте гаечный ключ в режиме «Стороны предметов» на любом блоке реактора. Каждая настройка охватывает целую сторону. Повернитесь к контроллеру снаружи, чтобы определить переднюю, левую и правую стороны. Если вы установите для крыши значение «Вставка», а для пола — значение «Извлечение», трубы на крыше будут только доставлять предметы, а те, что под полом, — только собирать их.

Вставьте чашки в верхний слот порта для тарелки между сеткой колоний и выходами. Под ним выходят колонизированные блюда. Пустая посуда выходит на нижний ряд между питательными веществами и улучшениями. Трубы могут достигать этих пазов с тех же сторон, что и другие пазы.

Наполненная тарелка загружает всю свою колонию в первый свободный слот. Если все слоты заняты, блюдо может поменять свою колонию на самую старую стареющую колонию и вынести ее. Он ожидает, все ли колонии здоровы или выход колоний порта заполнен.

Пустая чашка удаляет самую старую стареющую колонию, ожидая, пока она станет доступной. Порт не примет обратно стареющую колонию, поэтому один и тот же сундук может доставлять и собирать посуду. Чтобы удалить здоровую колонию вручную, щелкните ее слот пустой чашкой.

Трубы и бункеры могут заполнять слоты для питательных веществ, улучшений и порта для блюда, а также извлекать их из выходных слотов и порта для блюда. Держите бункеры подальше от люков в крыше. Если вы поместите один над люком, он заблокирует луч.

Попробуйте поставить сундук и бункер в одном углу крыши для хранения питательных веществ. Направьте лучи на люки на остальной части крыши и собирайте предметы с помощью бункеров под полом. Колония в верхней части может заполнить выходной слот примерно за десять секунд, поэтому используйте более одного бункера, когда ваши колонии растут так быстро.

***

## <Color id="gold">Рецепт</Color>

<RecipeFor id="industrial_bio_reactor"/>

***

## <Color id="gold">Более сильные лучи</Color>

Найдите точку доступа, необходимую для колоний и установленных вами обновлений. Скорость производства луча зависит от квадратного корня из (входящая AP ÷ требуемая AP) выше этой суммы.

| Луч, как кратный тому, что ему нужно | Скорость |
|---|---|
| 1× | ×1 (нормальный) |
| 4× | ×2 |
| 9× | ×3 |
| 16× | ×4 |

Четырехкратная требуемая точка доступа удваивает скорость луча. Благодаря обновлению скорости ×1,5 вы получите скорость производства ×3. Реактор использует еду за время, потраченное на работу, поэтому более сильный луч дает вам больше предметов из каждого питательного вещества. Наведите указатель мыши на стрелку прогресса, чтобы проверить скорость луча и общую скорость с улучшениями. Джейд также показывает скорость луча.

Сравните другие машины в [Более сильные лучи](nautec:getting_started/stronger_beams.md).
