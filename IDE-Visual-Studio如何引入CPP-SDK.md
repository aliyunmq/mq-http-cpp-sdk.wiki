### 前置
1. 确定编译的版本，使用命令`scons`编译出正常版本， `scons debug=1`编译出debug版本
2. 一般来说scons依赖您的平台决定编译出的是32位还是64位。

### vs2015设置注意事项，32位release版本
1. 项目属性--》配置属性--》连接器--》常规--》附加库目录，这里要添加2个，一个是mq-http-sdk编译出的mqcpp.lib文件夹路径，另外一个是mq-http-sdk 文件夹lib下的外部库路径windows\I386
2. 项目属性--》配置属性--》连接器--》输入--》附加依赖项 ，添加：Dbghelp.lib、mqcpp.lib、libcurl.lib、libeay32MT.lib、ssleay32MT.lib
3. 项目属性--》配置属性--》C/C++ --》 代码生成 --》运行库， 选择多线程（MT）
4. 项目属性--》配置属性--》VC++目录--》包含目录，这里增加sdk编译出来的include目录


### vs2015设置注意事项，64位release版本
1. 项目属性--》配置属性--》连接器--》常规--》附加库目录，这里要添加2个，一个是mq-http-sdk编译出的mqcpp.lib文件夹路径，另外一个是mq-http-sdk 文件夹lib下的外部库路径windows\AMD64
2. 项目属性--》配置属性--》连接器--》输入--》附加依赖项 ，添加：Dbghelp.lib、mqcpp.lib、libcurl.lib、libeay32MT.lib、ssleay32MT.lib
3. 项目属性--》配置属性--》C/C++ --》 代码生成 --》运行库， 选择多线程（MT）
4. 项目属性--》配置属性--》VC++目录--》包含目录，这里增加sdk编译出来的include目录


### vs2015设置注意事项，32位debug版本(使用scons debug=1编译)
1. 项目属性--》配置属性--》连接器--》常规--》附加库目录，这里要添加2个，一个是mq-http-sdk编译出的mqcpp.lib文件夹路径，另外一个是mq-http-sdk 文件夹lib下的外部库路径windows\I386
2. 项目属性--》配置属性--》连接器--》输入--》附加依赖项 ，添加：Dbghelp.lib、mqcpp.lib、libcurl_debug.lib、libeay32MTd.lib、ssleay32MTd.lib
3. 项目属性--》配置属性--》C/C++ --》 代码生成 --》运行库， 选择多线程调试（MTd））
4. 项目属性--》配置属性--》VC++目录--》包含目录，这里增加sdk编译出来的include目录

### vs2015设置注意事项，64位debug版本(使用scons debug=1编译)
1. 项目属性--》配置属性--》连接器--》常规--》附加库目录，这里要添加2个，一个是mq-http-sdk编译出的mqcpp.lib文件夹路径，另外一个是mq-http-sdk 文件夹lib下的外部库路径windows\AMD64
2. 项目属性--》配置属性--》连接器--》输入--》附加依赖项 ，添加：Dbghelp.lib、mqcpp.lib、libcurl_debug.lib、libeay32MTd.lib、ssleay32MTd.lib
3. 项目属性--》配置属性--》C/C++ --》 代码生成 --》运行库， 选择多线程调试（MTd））
4. 项目属性--》配置属性--》VC++目录--》包含目录，这里增加sdk编译出来的include目录