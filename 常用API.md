# 核心头文件
* <qgsapplication.h>：QGIS 应用程序类，管理 QGIS 环境的全局状态和设置。
* <qgsmapcanvas.h>：地图画布类，用于在界面中显示地图数据。
* <qgsvectorlayer.h>：矢量图层类，用于加载和管理矢量数据。
* <qgsrasterlayer.h>：栅格图层类，用于加载和管理栅格数据。
# 符号化和渲染
* <qgsrenderer.h>：渲染器基类，定义如何渲染图层中的要素。
* <qgssymbollayer.h>：符号图层类，用于定义要素的符号样式。
* <qgssymbol.h>：符号类，定义要素的渲染样式，如颜色、大小等。
# 数据访问和操作
* <qgsproviderregistry.h>：数据提供者注册类，管理各种数据源的注册和访问。
* <qgsvectorfilewriter.h>：矢量文件写入器，用于将矢量数据写入文件。
* <qgsfeature.h>：要素类，表示地理要素的数据结构和属性。
# 界面与交互
* <qgsmaptool.h>：地图工具基类，用于处理地图的交互操作，如平移、缩放等。
* <qgsmaptoolidentify.h>：识别地图工具，用于在地图上识别要素属性。
# 项目管理
* <qgsproject.h>：项目类，管理当前 QGIS 项目的状态、图层、坐标系统等信息。
* <qgsmaplayerregistry.h>：地图图层注册类，管理当前项目中的地图图层。
# 其他
* <qgsexpression.h>：表达式类，用于在 QGIS 中执行和评估表达式。
* <qgsexpressioncontext.h>：表达式上下文类，定义表达式的评估环境。
# 常用类
* QgsApplication：QGIS 应用程序类，管理 QGIS 的全局状态和设置。
* QgsMapCanvas：地图画布类，用于在界面中显示地图数据。
* QgsVectorLayer：矢量图层类，用于加载和管理矢量数据。
* QgsRasterLayer：栅格图层类，用于加载和管理栅格数据。
* QgsRenderer：渲染器基类，定义如何渲染图层中的要素。
* QgsSymbol：符号类，定义要素的渲染样式。
* QgsFeature：要素类，表示地理要素的数据结构和属性。
* QgsMapTool：地图工具基类，处理地图的交互操作。
* QgsProject：项目类，管理当前 QGIS 项目的状态、图层、坐标系统等信息。
* QgsMapLayerRegistry：地图图层注册类，管理当前项目中的地图图层。
# 常用函数
* QgsApplication::instance()：获取 QGIS 应用程序的实例。
* QgsMapCanvas::setExtent(const QgsRectangle &extent)：设置地图画布的显示范围。
* QgsVectorLayer::getFeatures()：获取矢量图层中的要素。
* QgsRenderer::symbolForFeature(const QgsFeature &feature)：根据要素获取符号。
* QgsSymbol::setColor(const QColor &color)：设置符号的颜色。
* QgsMapToolIdentify::identify(QgsMapMouseEvent *e)：在地图上执行要素识别操作。
* QgsProject::instance()：获取项目的单例实例。
* QgsMapLayerRegistry::instance()：获取地图图层注册类的实例。
