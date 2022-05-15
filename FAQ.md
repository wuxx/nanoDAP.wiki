# DAP需要安装哪些驱动？
DAP包含调试下载和串口2种功能，驱动说明如下：
1. 调试下载不需要安装驱动（win7/win10）  
2. 只有在win7下使用串口才需要安装串口驱动（win10一般自带串口驱动）  

# 我想单独烧录hex或者bin文件，但不想安装keil或者iar之类的开发IDE，应该怎么办？
DAP烧录单独hex或者bin推荐使用openocd或者pyocd，openocd可烧录市面上常见的芯片（如ST系列单片机），pyocd可根据芯片厂家提供的pack包即可烧录，使用上更加灵活，一般情况推荐使用pyocd进行烧录，我们分别集成提供了2种工具包，无需安装，只需下载下来即可使用，详细使用请参考仓库中的手册说明  
- openocd:  
[github.com/wuxx/openocd-toolbox](github.com/wuxx/openocd-toolbox)
- pyocd:  
[github.com/wuxx/pyocd-toolbox](github.com/wuxx/pyocd-toolbox)