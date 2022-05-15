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

# 无法正常烧录，提示SWD/JTAG Communication Failure，如何解决？
DAP提示SWD/JTAG Communication Failure或者 RDDI DAP Error 问题排查方法
此种现象是DAP没有检测到目标芯片，什么都不接，出来的就是这个问题现象，最大可能性是接线不对或者接触不良，可根据以下方法排查：
0. 打开Keil Debug -> Settings 标签页检查，注意SWJ勾选框必须勾选  
1. 检查一下接线是否接错，或者接触不良，重新插拔，或者换组杜邦线试试看（注意：杜邦线长度最好不要超过30cm）  
2. 排查目标板供电是否充足，若目标板功耗较高，尝试目标板单独供电，DAP不对其供电  
3. 尝试换一块板子试试看，检查是否下载器问题  
4. 尝试换一个下载器测试板子，检查是否是板子的问题  
5. 按住目标板的复位按键，再打开这个页面，看其是否有反应，若按住复位按键可以检测到目标芯片，则可根据如下方法解决 
 github.com/wuxx/nanoDAP/wiki/nanoDAP%E4%BD%BF%E7%94%A8%E7%96%91%E9%9A%BE%E6%9D%82%E7%97%87%E8%A7%A3%E6%9E%90
