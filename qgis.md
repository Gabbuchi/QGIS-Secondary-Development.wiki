# 常用API：
## QgsLayerTreeMapCanvasBridge：
### 初始化与设置相关函数：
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