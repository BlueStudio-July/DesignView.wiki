clickstatus 又为 打开条件 点击条件

# 如何写条件表达式
 格式为

      %papi变量% 表达式符号 数据

 例如 

       %player_level% > 10

这样即可判断玩家等级大于10级.

**表达式符号**

      > 大于
      < 小于
      = 等于
      >= 大于或等于
      <= 小于或等于


# Gui打开条件格式写法

     clickstatus:
       节点名(随意不重复即可): 
         priority: 判断优先级
         status: 条件表达式  
         nobadCommands: 未达到条件以本插件的格式来执行操作
       节点名:
        ......:
        .........:
         ....................

按照这样上面.....的格式即可继续写下去 判断条件的优先级越高越早


# 按钮点击条件写法
     clickstatus:
       commands: 点击条件成立后以本插件的格式来执行操作
       customstatus:
         节点名(随意不重复即可): 
           priority: 判断优先级
           status: 条件表达式  
           nobadCommands: 未达到条件以本插件的格式来执行操作
         节点名:
            ......:
            .........:
            ....................

按照这样上面.....的格式即可继续写下去 判断条件的优先级越高越早

### 本插件Commands格式

[点击查看格式](https://github.com/BlueStudio-July/DesignView/wiki/Commands)
