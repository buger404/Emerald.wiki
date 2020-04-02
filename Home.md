欢迎来到Emerald文档。
    
# 注意
Emerald的资源管理器右键菜单需要使用Emerald Builder的设置删除。
# Emerald 是什么
Emerald是用于Visual Basic 6.0制作游戏的绘图框架。封装了`GDI`，`GDI+`和`Bass`，编写了一些游戏需要的功能供直接调用，简便了VB6制作现代化的UI，降低了自绘游戏门槛。  
Emerald将会自动从Gitee检查框架更新，开发者可以根据需要提供自身工程的Emerald相关的代码文件。
# Emerald Builder 是什么
Emerald Builder是用于快速创建Emerald工程的工具，省去了手动引用大批文件的麻烦。
# 为什么使用引用代码的模式而不使用Active DLL
如果Emerald拥有大量开发者，这些开发者就可以自由地修改Emerald，为Emerald添加自己需要的功能，若开发者数量庞大，甚至可以制作“Emerald 插件”并在技术圈中交流。  
同时可以省去需要管理员权限注册DLL的麻烦，以及DLL版本兼容问题。