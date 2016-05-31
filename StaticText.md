StaticText (парный)

`<staticText>` - постоянный тест, который не зависит от каких-либо источников данных.

Дочерние элементы:

* `<reportElement/>`
* `<textElement/>`
* `<text></text>`

Атрибуты `<textElement>` 

- `textAlignment` - выравнивание текста `(Left|Center|Right|Justified)` - необязателен

- `textVAlignment` - вертикальное выравнивание текста `(Top|Middle|Bottom)` - необязателен

Пример использования:

`<staticText>`

        <reportElement x="20" y="20" width="250" height="20" />

		<textElement textAlignment="Right" textVAlignment="Top" />

        <text><![CDATA[$P{i am staticText}]]></text>

`</staticText>`
