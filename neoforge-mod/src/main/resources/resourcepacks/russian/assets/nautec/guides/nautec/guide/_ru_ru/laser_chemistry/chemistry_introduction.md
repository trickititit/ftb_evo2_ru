---
navigation:
  title: "Химические жидкости"
  icon: nautec:eas_bucket
  position: 3
  parent: laser_chemistry/laser_chemistry-index.md
item_ids:
  - nautec:eas_bucket
  - nautec:saltwater_bucket
  - nautec:oil_bucket
  - nautec:glass_vial
  - nautec:eas_vial
  - nautec:salt
---

# <Color id="light_purple">Химические жидкости</Color>

<Column alignItems="center" fullWidth={true}>
  <ItemImage id="eas_bucket" scale="2"/>
  Используйте соленую воду для смешивания, EAS для пропитки инструментов и травильную кислоту для очистки остатков.
</Column>

Соленая вода является основой почти каждого рецепта [Смеситель](mixer.md). Миксер превращает его в электролитную сыворотку от водорослей (EAS) и травильную кислоту.

***

<Row>
  <ItemImage id="saltwater_bucket"/>
  ### <Color id="aqua">Соленая вода</Color>
</Row>

Наберите соленую воду из [Глубоководный сток](drain.md) с помощью ведра или трубы. При минимальной мощности луча он закачивает в свой резервуар около 500 mB в секунду.

Вы также можете смешать одну соль с 1000 mB простой воды в [Смеситель](mixer.md). Через 5 секунд у вас будет 1000 mB соленой воды.

Если вы попытаетесь наполнить ведро в океане, вы обычно получите простую воду. Некоторые пакеты позволяют собирать соленую воду непосредственно из источника океанской воды.

***

<Row>
  <ItemImage id="eas_bucket"/>
  ### <Color id="aqua">Электролитная сыворотка от водорослей (EAS)</Color>
</Row>

Сделайте EAS из соленой воды в [Смеситель](mixer.md), а затем используйте его, чтобы разблокировать способности в [Инструменты из аквариумной стали](tools.md).

Вылейте исходный блок EAS и поместите в него инструмент. Примерно через 7,5 секунд источник исчезнет, ​​а инструмент сохранит свои возможности. Оставьте одно ведро на каждый инструмент.

***

<Row>
  <ItemImage id="etching_acid_bucket"/>
  ### <Color id="aqua">Травильная кислота</Color>
</Row>

Очищает ржавчину с ящиков и старых деталей. Сделайте это в [Смеситель](mixer.md) или с помощью крафта. См. [Травление ящиков и предметов](nautec:getting_started/etching.md).

***

<Row>
  <ItemImage id="oil_bucket"/>
  ### <Color id="aqua">Масло</Color>
</Row>

Ищите масло через <ItemLink id="oil_barrel"/>s.

***

<Row>
  <ItemImage id="biodiesel_bucket"/>
  ### <Color id="aqua">Биодизель</Color>
</Row>

Очищено из масла и соли в [Смеситель](mixer.md). В [Генератор сгорания](nautec:getting_started/combustion_dynamo.md) оно горит дольше и горячее, чем масло.

***

## <Color id="gold">Флаконы и соль</Color>

<Row>
  <ItemImage id="glass_vial"/>
  ### <Color id="aqua">Стеклянный флакон</Color>
</Row>

<Recipe id="nautec:glass_vial"/>

<Row>
  <ItemImage id="eas_vial"/>
  ### <Color id="aqua">Флакон с электролитной сывороткой от водорослей (EAS)</Color>
</Row>

Ведро EAS и три стеклянных флакона создают три флакона EAS, и вы возвращаете пустое ведро. Стеклянные флаконы и флакон EAS попадают в <ItemLink id="syringe_robot_arm"/>.

<Recipe id="nautec:eas_vial"/>

<Row>
  <ItemImage id="salt"/>
  ### <Color id="aqua">Соль</Color>
</Row>

Появляется в качестве улова в удачных рыболовных зонах. См. [Рыбалка](nautec:getting_started/fishing.md). [Тепловой вентиляционный кран](nautec:getting_started/ocean_generators.md) также оставляет одну соль на каждые 1000 mB соленой воды, которую он кипятит. Соль и вода образуют соленую воду в [Смеситель](mixer.md).
