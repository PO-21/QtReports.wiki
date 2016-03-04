***
* `bool getParam( const QString & name, QVariant & result )`

Получить параметры. Name - имя параметра, result -
***
* `bool getField( const QString & queryName, const QString & columnName, int row, QVariant &result )`

Получить поле. ColemnName - имя столбца, row - номер строки, result - 
***
* `bool getField( const QString & queryName, int column, int row, QVariant & result )`


Получить поле. ColemnName - имя столбца, row - номер строки, result - 
***
* `void addParam( const QString & name, const QVariant & value )`

Добавить параметр. name - имя параметра, value - значение параметра.
***
* `void addExecutedQuery( const QString & name, const QSqlQueryModelPtr & model )`


***
* `const QString   getError() const`
Получить последнюю ошибку.