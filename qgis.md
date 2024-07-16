# 常用API：
## QgsLayerTreeMapCanvasBridge：
* void setLayerTree(QgsLayerTree *tree)：设置图层树对象，建立桥梁与图层树之间的连接。
* void setMapCanvas(QgsMapCanvas *canvas)：设置地图画布对象，建立桥梁与地图画布之间的连接。
* void setCanvasLayersSyncEnabled(bool enabled)：设置是否启用地图画布与图层树之间的同步。
* void canvasExtentChanged(const QgsRectangle &rect)：当地图画布视图范围发生变化时发送的信号。
* void layersChanged()：当图层树中的图层发生变化时发送的信号。
* void setLayerVisible(QgsLayerTreeLayer *node, bool visible)：设置图层是否可见。
* void setLayerOpacity(QgsLayerTreeLayer *node, qreal opacity)：设置图层的透明度。
* void setLayerStyle(QgsLayerTreeLayer *node, const QString &style)：设置图层的样式。
* void zoomToLayerExtent(QgsLayerTreeLayer *node)：将地图画布缩放到指定图层的范围。
* void refreshMapCanvas()：刷新地图画布，使得最新的图层设置生效。
* void updateLayerTreeFromCanvas()：从地图画布更新图层树的状态，确保两者同步。
* void mapCanvasLayersSyncEnabled()：返回是否启用了地图画布与图层树的同步。