StaticText (парный)

`<staticText>` - постоянный тест, который не зависит от каких-либо источников данных.

Дочерние элементы:

* `<reportElement/>`
* `<textElement/>`
* `<text></text>`

Атрибуты `<textElement>` 

- `<textAlignment>` - выравнивание текста `(Left|Center|Right|Justified)`

- `<verticalAlignment - вертикальное выравнивание текста `(Top|Middle|Bottom)`

Пример использования:

`<staticText>`

     `<reportElement x="0" y="40" width="500" height="20"/>`

     `<textElement verticalAlignment="Top" textAligment="Right"/>`

     `<text><![CDATA[Это пример использования форматирования с помощью `textElement]]></text>`

</ststicText>`
