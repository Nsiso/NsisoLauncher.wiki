## 用户帮助
**异常流程：**
**解析版本 -> 尝试解压naive包中dll ->无法找到native包 -> 抛出该异常**<br/>

该异常是因为启动器在启动时无法找到需要的native库文件，导致无法检查/解压依赖DLL库文件<br/>
native库是一个jar包，您将其解压后能见到其中的dll文件<br/>
启动时Minecraft不仅需要依靠jar包库，还需要依靠一些在windows上使用的dll库<br/>
如果该dll库不存在，将会导致游戏无法正常运行（闪退/崩溃/功能缺失/卡顿等）<br/>

**解决方案：**<br/>
一般来说启动器会自动为您补全native库，但某种原因会导致该功能失效<br/>
更多情况下，是因为启动器设置中关闭了自动补全游戏文件功能<br/>
请进入设置，打开自动补全功能<br/>
若还是不行，请尝试重启，打开开发者模式在GITHUB Issues中将报告反馈给我们<br/>

## 开发者帮助
该启动异常（继承系统异常）中有两个扩展成员：<br/>
`public Native LostNative { get; private set; }
public string LostPath { get; private set; }`<br/>
LostNative是丢失Native的Native信息实例，其中包括包名，库名，版本等信息，不可写<br/>
LostPath是丢失Native的String路径，路径根据核心GameRootPath来决定是绝对路径还是相对路径，不可写<br/>
在基类的Message中会说明丢失Native的名称和路径<br/>