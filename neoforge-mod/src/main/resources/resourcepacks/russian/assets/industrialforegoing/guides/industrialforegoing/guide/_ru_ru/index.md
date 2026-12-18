---
navigation:
  title: "IF Мицелиальные генераторы"
  icon: industrialforegoing:mycelial_reactor
  position: 0
item_ids:
  - industrialforegoing:mycelial_reactor
  - industrialforegoing:mycelial_furnace
  - industrialforegoing:mycelial_slimey
  - industrialforegoing:mycelial_culinary
  - industrialforegoing:mycelial_potion
  - industrialforegoing:mycelial_disenchantment
  - industrialforegoing:mycelial_ender
  - industrialforegoing:mycelial_explosive
  - industrialforegoing:mycelial_frosty
  - industrialforegoing:mycelial_halitosis
  - industrialforegoing:mycelial_magma
  - industrialforegoing:mycelial_pink
  - industrialforegoing:mycelial_netherstar
  - industrialforegoing:mycelial_death
  - industrialforegoing:mycelial_rocket
  - industrialforegoing:mycelial_crimed
  - industrialforegoing:mycelial_meatallurgic
---

<Column alignItems="center" fullWidth={true}>
  # <Color id="gold">Мицелиальные генераторы</Color>

  <ItemImage id="industrialforegoing:mycelial_reactor" scale="2"/>

  Существует 16 мицелиальных генераторов, каждый из которых сжигает свой вид топлива. Запустите по одному экземпляру каждого типа одновременно, и <ItemLink id="industrialforegoing:mycelial_reactor"/> составит 1 000 000 FE/t.
</Column>

***

<Column alignItems="center" fullWidth={true}>
  ## <Color id="gold">Мицелиальный реактор</Color>
</Column>

<ItemImage id="minecraft:air" scale="0.25"/>

1. Разместите мицелиальный реактор и все 16 генераторов вручную, поскольку в реакторе учитываются только генераторы, установленные одним и тем же игроком.
2. Следите за тем, чтобы каждый генератор постоянно сжигал топливо. Если один перестанет гореть, реактор также остановится, пока все 16 снова не загорятся.
3. Сначала убедитесь, что питание отключено от каждого генератора, а не только от реактора, поскольку остановленный генератор также останавливает реактор.

Каждый генератор и реактор передают энергию в любой блок рядом с ними, который ее принимает. Реактор вмещает 100 000 000 FE и не использует собственного топлива.

<ItemImage id="minecraft:air" scale="0.5"/>

<Column alignItems="center" fullWidth={true}>
  ## <Color id="gold">Реакторы области действия</Color>
</Column>

Эти генераторы влияют на каждого моба и игрока в пределах 3 блоков (не подверженных воздействию стен) во время бега:

| Генератор | Эффект |
|---|---|
| <ItemImage id="industrialforegoing:mycelial_death"/> Смерть | Наносит 0,5 урона каждые 5 тиков |
| <ItemImage id="industrialforegoing:mycelial_explosive"/> Взрывчатка | Вызывает взрывы, которые причиняют боль, но не ломают блоки |
| <ItemImage id="industrialforegoing:mycelial_netherstar"/> Звезда Пустоты | Увядание III |
| <ItemImage id="industrialforegoing:mycelial_frosty"/> Морозный | Медлительность V |
| <ItemImage id="industrialforegoing:mycelial_rocket"/> Ракета | Левитация III |

<ItemImage id="minecraft:air" scale="0.5"/>

<Column alignItems="center" fullWidth={true}>
  ## <Color id="gold">Простые генераторы кадров</Color>
</Column>

<ItemImage id="minecraft:air" scale="0.5"/>

| Генератор | Топливо | FE/t |
|---|---|:---:|
| <ItemImage id="industrialforegoing:mycelial_furnace"/> Печь | Все, что горит в печи, пока горит в печи | 80 |
| <ItemImage id="industrialforegoing:mycelial_culinary"/> Кулинария | Любая еда. Более сытная пища горит дольше и дает больше энергии | Варьируется |
| <ItemImage id="industrialforegoing:mycelial_frosty"/> Морозный | Лед, паковый лед, голубой лед, снежные глыбы, снежки и снег. Blue Ice длится в 9 раз дольше, чем Ice | от 2 до 40 |
| <ItemImage id="industrialforegoing:mycelial_pink"/> Розовый | Любой предмет со словом «розовый» в идентификаторе, например, Розовая слизь или Розовая краска | 135 |

<ItemImage id="minecraft:air" scale="0.5"/>

<Column alignItems="center" fullWidth={true}>
  ## <Color id="gold">Расширенные генераторы кадров</Color>
</Column>

<ItemImage id="minecraft:air" scale="0.25"/>

Генератор разочарования оставляет простой предмет или книгу в выходном слоте, а генератор зелий оставляет стеклянную бутылку. Оба перестанут работать, пока не будут удалены, поэтому используйте их повторно или аннулируйте.

| Генератор | Топливо | FE/t |
|---|---|:---:|
| <ItemImage id="industrialforegoing:mycelial_crimed"/> Преступник | Пустотовые грибы, корни, ростки и лозы, Грибные фонари и блоки от бородавок | от 20 до 40 |
| <ItemImage id="industrialforegoing:mycelial_death"/> Смерть | Гнилая плоть, кости, костяные блоки и черепа иссохших скелетов | 20 |
| <ItemImage id="industrialforegoing:mycelial_disenchantment"/> Разочарование | Зачарованные предметы и книги. Более высокие уровни дают больше силы | Варьируется |
| <ItemImage id="industrialforegoing:mycelial_ender"/> Эндер | Жемчуг Эндера, или Глаза Эндера, для удвоения времени и силы | 40 или 80 |
| <ItemImage id="industrialforegoing:mycelial_explosive"/> Взрывчатка | Порох, или тротил в 8 раз дольше | 160 |
| <ItemImage id="industrialforegoing:mycelial_magma"/> Магма | 250 МБ лавы за каждый запуск, удвоено с помощью Redstone Dust | 50 или 100 |
| <ItemImage id="industrialforegoing:mycelial_potion"/> Зелье | Зелья. Более сильные эффекты дают больше силы, а брызги и задерживающиеся зелья еще больше | Варьируется |
| <ItemImage id="industrialforegoing:mycelial_rocket"/> Ракета | Фейерверк-ракеты. Более длительные полеты дают больше энергии, а больше звезд горят дольше | Варьируется |
| <ItemImage id="industrialforegoing:mycelial_slimey"/> Слизень | 250 МБ молока и 1 слизняк вместе | 200 |


<ItemImage id="minecraft:air" scale="0.5"/>

<Column alignItems="center" fullWidth={true}>
  ## <Color id="gold">Высшие генераторы кадров</Color>
</Column>

<ItemImage id="minecraft:air" scale="0.5"/>

| Генератор | Топливо | FE/t |
|---|---|:---:|
| <ItemImage id="industrialforegoing:mycelial_halitosis"/> Неприятный запах изо рта | Дыхание Дракона, по 10 минут | 40 |
| <ItemImage id="industrialforegoing:mycelial_meatallurgic"/> Металлургия | 250mB Жидкое мясо и любой слиток вместе | 200 |
| <ItemImage id="industrialforegoing:mycelial_netherstar"/> Звезда Пустоты | Звезды Пустоты, по 2 минуты каждая | 4000 |
