***
* `bool	beginPDFDrawing( const QString & path )` 

Эта функция задает формат и файл, в которые будет транслирован готовый отчет.Вызывается перед началом рисования один раз.
***
* `int beginObjectDrawing()`
 
Вызывается перед отрисовкой конкретного объекта, возвращает его код. Теперь все последующие действия (задание рабочей зоны, рисование объектов, задание стиля и пр.) будут ассоциированы с этим объектом.
***
* `bool setWorkspace( const QPoint & pos, const QSize & size )`
 
Устанавливает зону отрисовки для последнего объекта, вызвавшего begin_object_drawing(). Причем координаты x и y задаются относительно координат области объекта, вызвавшего setWorkspace выше. Т.е. рабочие области вкладываются.  Кроме того, рабочая область потомка не может выходить за пределы рабочей области родителя.
***
* `bool endObjectDrawing( int workspaceId )`

Заканчивает рисовать объект.
***
* `void pageDrawingComplete()`

Завершает отрисовку данной страницы, используется объектом Report.
***
* `bool drawLine( const QPoint & point1, const QPoint & point2 )` 

Рисует линию. point1 и point2 - начало и конец.
***
* `bool drawText( int x, int y, const QString & text )`

Рисует текст. x,y координаты начала, text текст.
***
* `void newPageRequest()

Вызывается, если объект требует новую страницу для отрисовки.
***
* `bool isNewPageRequested() const`

***
* `bool setCurrentPage( int index )`

***
* `int pagesCount() const`

Возвращает число страниц.
***
* `int currentPage() const`

Возвращает индекс текущей страницы.
***
* `void setStyle( int styleId )`

Устанавливает стиль.
***
* `const QString getLastError() const`

Возвращает последнюю ошибку.
***
protected:
***
* `void newPage()`

Создает новую страницу
***
* `void setStyle( const Style & style )`

Задает  стиль отрисовки.