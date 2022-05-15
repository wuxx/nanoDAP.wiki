# 如何不依赖开发IDE单独烧录hex或者bin文件
DAP烧录单独hex或者bin推荐使用openocd或者pyocd，openocd可烧录市面上常见的芯片（如ST系列单片机），pyocd可根据芯片厂家提供的pack包即可烧录，使用上更加灵活，一般情况推荐使用pyocd进行烧录，我们分别集成提供了2种工具包，无需安装，只需下载下来即可使用，详细使用请参考仓库中的手册说明
openocd:
github.com/wuxx/openocd-toolbox
pyocd:
github.com/wuxx/pyocd-toolbox