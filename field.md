`<field>` - поле отчета представляет собой единственный способ отображения данных из источника в отчете шаблона, 
и использовать эти данные в выражениях отчетов, чтобы получить желаемый результат.

`<!ELEMENT field (property*, fieldDescription?)>`

`<!ATTLIST filed` 

`name CDATA #REQUIRED`

`lass CDATA "java.lang.String">`

`<!ELEMENT fieldDescription(#PCDATA)>`

При использовании запроса SQL в отчете, необходимо убедиться, что столбец для каждого поля, полученный после
выполнения запроса. Соответсвующий столбец должен нести то же самое имя и имеют один и тот же тип данных,
что и поле, которое отображает его.

## Пример:

EmployeeID int 4

LastName varchar 50

FirstName varchar 50

HireDate datetime 8

Поля отчета следует указать следующим образом:

`<field name="EmployeeID" class="java.lang.Integer"/>`

`<field name="LastName" class="java.lang.String"/>`

`<field name="FirstName" class="java.lang.String"/>`

`<field name="HireDate" class="java.util.Data"/>`

name - атрибут имени элемента <field> является обязательным. Это позволяет ссылаться на поле в отчете по названию.

class - второй атрибут <field> определяет имя класса для назначений полей. По умолчанию является java.lang.String,
но оно может быть изменено на любой класс доступный во время выполнения.

`<fieldDescription>` - это дополнительный текстовый фрагмент может оказаться очень полезным при реализации
пользовательских данных. Например, вы можете хранить в нем ключ, или любую информацию, которая может
понадобиться для того, чтобы восстановить значение поля из источника пользовательских данных во время выполнения.

`<field name="PersonName" class="java.lang.String" isForPromting="true">`

`<fieldDescription>PERSON NAME</fieldDescription>`

`</field>`