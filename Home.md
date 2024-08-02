# 常用类及其函数：
## 获取当前vectorlayer
* QgsVectorLayer* layer = qobject_cast<QgsVectorLayer*>(mapcanvas->layer(0));
## QgsVectorLayer
### 初始化相关
* QgsVectorLayer(const QString &layerPath, const QString &baseName, const QString &providerKey)：构造函数，根据文件路径创建矢量图层。
* bool isValid()：检查图层是否有效。
* bool readLayerXML(const QDomNode &layerNode)：从 XML 中读取图层设置。
* bool writeLayerXML(QDomNode &layerNode, QDomDocument &doc)：将图层设置写入 XML。
* QgsWkbTypes geometryType:返回当前的几何类型，可结合QgsWkbTypes类提供的静态函数使用。
### 符号和样式
* void setRenderer(QgsFeatureRenderer *renderer)：设置图层的特征渲染器，用于定义如何显示图层中的要素。
* QgsFeatureRenderer *renderer()：返回图层的特征渲染器。
* void setLayerTransparency(int transparency)：设置图层的透明度。
* int transparency()：返回图层的透明度。
### 数据操作
* bool startEditing()：开始编辑图层的要素。
* bool commitChanges()：提交编辑的更改到图层。
* bool addFeature(const QgsFeature &feature)：向图层添加新的要素。
* bool deleteFeature(int featureId)：删除指定 ID 的要素。
### 数据访问
* QgsFeatureIterator getFeatures(const QgsFeatureRequest &request = QgsFeatureRequest())：根据请求获取图层中的要素迭代器。
* QgsFeature *getFeature(int featureId)：根据要素 ID 获取图层中的要素对象。

## QgsProject
### 初始化相关
* QgsProject()：构造函数，创建一个新的项目对象。
* static QgsProject *instance()：获取项目的单例实例。
* bool read(const QString &filename)：从文件中读取项目。
* bool write(const QString &filename)：将项目写入文件。
### 项目信息
* QString fileName()：返回当前项目的文件名。
* void setTitle(const QString &title)：设置项目的标题。
* QString title()：返回项目的标题。
### 图层相关
* bool addMapLayer(QgsMapLayer *layer, bool addToLegend = true)：添加地图图层到项目中。
* void removeMapLayer(const QString &layerId)：从项目中移除指定 ID 的地图图层。
* QList<QgsMapLayer *> mapLayers()：返回当前项目中所有地图图层的列表。
* QgsMapLayer *mapLayer(const QString &layerId)：根据图层 ID 获取地图图层对象。
### 坐标相关
* void setDefaultCrs(const QgsCoordinateReferenceSystem &crs)：设置项目的默认坐标系统。
* QgsCoordinateReferenceSystem defaultCrs()：返回项目的默认坐标系统。
* bool setLayerCrs(const QString &layerId, const QgsCoordinateReferenceSystem &crs)：设置指定图层的坐标系统。
*QgsCoordinateReferenceSystem layerCrs(const QString &layerId)：返回指定图层的坐标系统。
### 其它
* bool write()：将项目保存到其当前文件名中。
* void clear()：清除项目中的所有图层和设置，相当于重置项目状态。
* void layerTreeChanged()：当图层树结构或属性发生变化时发出信号，通常用于刷新地图视图。
## QgsLayerTreeMapCanvasBridge：
### 初始化与设置相关函数：
* QgsLayerTreeMapCanvasBridge(QObject *parent = nullptr)：构造函数
* void setLayerTree(QgsLayerTree *tree)：设置图层树对象，建立桥梁与图层树之间的连接。
* void setMapCanvas(QgsMapCanvas *canvas)：设置地图画布对象，建立桥梁与地图画布之间的连接。
### 信号
* void setCanvasLayersSyncEnabled(bool enabled)：设置是否启用地图画布与图层树之间的同步。
* void canvasExtentChanged(const QgsRectangle &rect)：当地图画布视图范围发生变化时发送的信号。
* void layersChanged()：当图层树中的图层发生变化时发送的信号。
### 图层与画布
* void setLayerVisible(QgsLayerTreeLayer *node, bool visible)：设置图层是否可见。
* void setLayerOpacity(QgsLayerTreeLayer *node, qreal opacity)：设置图层的透明度。
* void setLayerStyle(QgsLayerTreeLayer *node, const QString &style)：设置图层的样式。
* void zoomToLayerExtent(QgsLayerTreeLayer *node)：将地图画布缩放到指定图层的范围。
### 其它
* void refreshMapCanvas()：刷新地图画布，使得最新的图层设置生效。
* void updateLayerTreeFromCanvas()：从地图画布更新图层树的状态，确保两者同步。
* void mapCanvasLayersSyncEnabled()：返回是否启用了地图画布与图层树的同步。
## QgsMapCanvas
### 初始化
* QgsMapCanvas(QWidget *parent = nullptr)：构造函数
* void setLayerSet(const QStringList &layerIds)：设置要在地图画布上显示的图层集合。
* void setExtent(const QgsRectangle &extent)：设置地图画布的显示范围。
* void setDestinationCrs(const QgsCoordinateReferenceSystem &crs)：设置地图画布的目标坐标系。
### 图层管理
* void setLayerSet(const QStringList &layerIds)：设置要在地图画布上显示的图层集合。
* void setLayerVisibilityPreset(const QString &presetId)：根据预设 ID 设置图层可见性。
* void setLayerSet(const QStringList &layerIds)：设置要在地图画布上显示的图层集合。
### 事件处理和交互
* void panAction()：启用平移地图操作。
* void zoomIn()：放大地图视图。
* void zoomOut()：缩小地图视图。
* void zoomToPreviousExtent()：返回上一个视图范围。
* void zoomToNextExtent()：进入下一个视图范围。
* void mousePressEvent(QMouseEvent *event)：处理鼠标按下事件。
* void mouseReleaseEvent(QMouseEvent *event)：处理鼠标释放事件。
* void mouseMoveEvent(QMouseEvent *event)：处理鼠标移动事件。
## QgsMapToolIdentify：识别地图要素与交互
* https://api.qgis.org/api/3.20/classQgsMapToolIdentify.html
### 初始化
* QgsMapToolIdentify(QgsMapCanvas *canvas)：构造函数
* void setLayer(QgsMapLayer *layer)：设置要进行识别的图层
### 其它
* void setEnabledFeatureType(QgsMapToolIdentify::FeatureType type, bool enabled)：启用或禁用特定类型要素（点、线、面）的识别
* void setIdentifyMode(QgsMapToolIdentify::IdentifyMode mode)：设置识别模式，如单一要素、首要要素或所有要素
* virtual void canvasReleaseEvent(QgsMapMouseEvent *e)：当在地图画布上释放鼠标按钮时调用，执行要素识别操作
* const QList<QgsMapToolIdentify::IdentifyResult> &identifyResults() const：返回识别结果列表，包含最后一次执行识别操作后获取的所有识别结果
## QgsFeature：表示单个要素的类
* https://api.qgis.org/api/3.20/classQgsFeature.html
## QgsFeatureIterator：图层要素迭代器

## QgsMapToolPan:地图平移工具

## QgsMapToolZoom：地图放大缩小工具

## QgsFeatureIds:存储要素标识符，并支持快速增删改查等操作
### 初始化
* QgsFeatureIds()：构造函数，创建一个空的要素标识符集合。
* QgsFeatureIds(const QgsFeatureIds &other)：拷贝构造函数，用于从另一个 QgsFeatureIds 对象拷贝构造新对象。
* ~QgsFeatureIds()：析构函数，释放资源。
### 增加
* void add(QgsFeatureId fid)：向集合中添加指定的要素标识符。
* void add(const QgsFeatureIds &fids)：将另一个 QgsFeatureIds 对象中的所有要素标识符添加到当前集合中。
### 删除
* void remove(QgsFeatureId fid)：从集合中移除指定的要素标识符。
* void remove(const QgsFeatureIds &fids)：从集合中移除另一个 QgsFeatureIds 对象中的所有要素标识符。
* void clear()：清空集合，移除所有的要素标识符。
### 查找
* bool contains(QgsFeatureId fid) const：判断集合中是否包含指定的要素标识符。
* int size() const：返回集合中要素标识符的数量。
* QgsFeatureId at(int index) const：返回集合中指定索引位置的要素标识符。
* QgsFeatureId first() const：返回集合中第一个要素标识符。
* QgsFeatureId last() const：返回集合中最后一个要素标识符。
* bool isEmpty() const：判断集合是否为空。
## 抽象类 QgisSymbol
* QgisFillSymbol：设置填充颜色、属性等
* QgisMarkerSymbol: 设置标记的样式
* QgisLineSymbol: 设置线条的样式
## QgsWkbTypes：检查几何类型
### 提供多种静态函数来检查当前vectorlayer的几何类型
* QgsWkbTypes::UnknownGeometry: 未知几何类型。
* QgsWkbTypes::PointGeometry: 点几何类型。
* QgsWkbTypes::LineGeometry: 线几何类型。
* QgsWkbTypes::PolygonGeometry: 面几何类型（多边形）。
* QgsWkbTypes::MultiPointGeometry: 多点几何类型。
* QgsWkbTypes::MultiLineGeometry: 多线几何类型。
* QgsWkbTypes::MultiPolygonGeometry: 多面几何类型（多个多边形）
## QgsRubberBand：临时图层，用于绘制临时图形、高亮显示
## QGSLineSymbolLayer:继承自QgsSymbolLayer
* QgsMarkerLineSymbolLayer:marker类型边界线
* QgsSimpleLineSymbolLayer:线类型
* ...见官方wiki