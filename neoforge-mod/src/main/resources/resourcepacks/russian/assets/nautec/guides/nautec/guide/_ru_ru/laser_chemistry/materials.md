---
navigation:
  title: "Аквариумная сталь и чугун"
  icon: nautec:aquarine_steel_ingot
  position: 2
  parent: laser_chemistry/laser_chemistry-index.md
item_ids:
  - nautec:aquarine_steel_compound
  - nautec:aquarine_steel_ingot
  - nautec:aquarine_steel_block
  - nautec:cast_iron_compound
  - nautec:cast_iron_ingot
  - nautec:cast_iron_nugget
  - nautec:cast_iron_rod
  - nautec:cast_iron_block
  - nautec:laser_channeling_coil
  - nautec:whisk
  - nautec:broken_whisk
  - nautec:oil_barrel
---

# <Color id="light_purple">Акваринная сталь и чугун</Color>

<Column alignItems="center" fullWidth={true}>
  <ItemImage id="aquarine_steel_ingot" scale="2"/>
Изготовьте детали машин из аквариумной стали и чугуна или отремонтируйте сгоревшую катушку или сломанный венчик, найденные на морском дне.
</Column>

## <Color id="gold">Аквариновая сталь</Color>

<Row>
  <ItemImage id="aquarine_steel_compound"/>
  ### <Color id="aqua">Аквариновое стальное соединение</Color>
</Row>

Создайте смесь вручную или смешайте ее с соленой водой в [Смеситель](mixer.md). Миксер дает больше смеси при том же количестве сырого железа. Проверьте JEI, чтобы узнать рецепт.

<Recipe id="nautec:aquarine_steel_compound"/>

<Row>
  <ItemImage id="aquarine_steel_ingot"/>
  ### <Color id="aqua">Слиток аквариумной стали</Color>
</Row>

Поместите смесь под мощный лазерный луч. При любой чистоте вы получите один слиток через 5 секунд, поэтому одного Водного катализатора будет достаточно. Если вы можете обеспечить чистоту 2.0 или выше, вы получите два слитка за 4 секунды. См. [Трансформация предмета](nautec:getting_started/item_transformation.md).

<Row>
  <ItemImage id="aquarine_steel_block"/>
  ### <Color id="aqua">Аквариновый стальной блок</Color>
</Row>

Хранилище для девяти слитков.

<RecipeFor id="aquarine_steel_block"/>

***

## <Color id="gold">Чугун</Color>

<Row>
  <ItemImage id="cast_iron_compound"/>
  ### <Color id="aqua">Чугунное соединение</Color>
</Row>

<Recipe id="nautec:cast_iron_compound"/>

<Row>
  <ItemImage id="cast_iron_ingot"/>
  ### <Color id="aqua">Чугунный слиток</Color>
</Row>

Плавьте смесь в печи или в доменной печи в два раза быстрее.

<Recipe id="nautec:cast_iron_ingot_blasting"/>

Вы также можете восстановить чугун, взорвав утилизированное железо со дна моря. Якорь дает 11 слитков, а нефтяная бочка — 5.

<Recipe id="nautec:cast_iron_ingot_from_oil_barrel_blasting"/>

<Row>
  <ItemImage id="cast_iron_rod"/>
  ### <Color id="aqua">Чугунный стержень</Color>
</Row>

Используйте чугунные стержни для венчика или рыболовной станции. Проверьте их использование в JEI, чтобы узнать о других рецептах.

<Recipe id="nautec:cast_iron_rod"/>

<Row>
  <ItemImage id="cast_iron_nugget"/>
  ### <Color id="aqua">Чугунный самородок</Color>
</Row>

Превратите девять самородков в слиток или из слитка обратно в девять самородков. Используйте самородки, чтобы починить сломанный венчик.

<Row>
  <ItemImage id="cast_iron_block"/>
  ### <Color id="aqua">Чугунный блок</Color>
</Row>

Хранилище для девяти слитков.

<Recipe id="nautec:cast_iron_block_from_ingots"/>

<Row>
  <ItemImage id="oil_barrel"/>
  ### <Color id="aqua">Нефтяная бочка</Color>
</Row>

Масляная бочка вмещает до 8000 mB масла, включая совместимые масла из других модов. Щелкните правой кнопкой мыши крышку, чтобы открыть ее, чтобы трубы могли добраться до масла. Щелкните правой кнопкой мыши еще раз, чтобы закрыть его. Используйте кирку, чтобы переместить бочку, или доменную печь, чтобы собрать чугунные слитки.

<Recipe id="nautec:oil_barrel"/>

***

## <Color id="gold">Детали машин</Color>

<Row>
  <ItemImage id="laser_channeling_coil"/>
  ### <Color id="aqua">Лазерная направляющая катушка</Color>
</Row>

Бросьте <ItemLink id="burnt_coil"/> в луч чистотой не ниже 1,5 и оставьте его там на 10 секунд. Неусиленный водный катализатор имеет максимальную версию 1,2. Выстрелите из него в <ItemLink id="prismarine_crystal"/> и используйте исходящий луч или направьте луч из осколков кристалла прямо через <ItemLink id="focusing_lens"/>.

Сохраните первые катушки для зарядного устройства и призматической батареи. Использование катушки в JEI показывает другие машины, которые вы можете построить с ее помощью.

<Row>
  <ItemImage id="broken_whisk"/>
  ### <Color id="aqua">Сломанный венчик</Color>
</Row>

Ищите сломанный венчик среди руин океана или исследуйте сундуки аванпостов. Утонувшие иногда роняют один, а в удачных рыболовных зонах он может оказаться сокровищем.

<Row>
  <ItemImage id="whisk"/>
  ### <Color id="aqua">Венчик</Color>
</Row>

Волнующая часть [Смеситель](mixer.md). Почините сломанный венчик с помощью четырех чугунных самородков или создайте новый из чугунных стержней, осколка призмаринового кристалла и слитка аквариновой стали.

<Recipe id="nautec:whisk"/>
<Recipe id="nautec:whisk_from_cast_iron"/>
