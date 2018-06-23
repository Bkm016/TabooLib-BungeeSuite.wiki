### TBukkitChannel（me.skymc.taboolib.bungeesuite.TBukkitChannel）

> 负责插件信息的发送与接收。  

#### 新建频道

你可以通过以下方式来新建一个自定义的交流频道。

```java
TBukkitChannel channel = new TBukkitChannel(plugin);
```

或是使用由 `TabooLibBungeeSuite` 提供的默认频道。

```java
TBukkitChannel channel = TabooLibBukkit.getInst().getBukkitChannel();
```
---
### TBukkitChannelTask（me.skymc.taboolib.bungeesuite.bukkit.TBukkitChannelTask）

> 负责插件信息的处理和储存

#### 新建任务

你可以通过以下方式来新建一个任务

```java
/**
 * 方法内的参数为任务生命周期
 * 如果 BungeeCord 方在这段时间内没有处理该信息，则会执行超时方法
 * 
 * 参数可省略，默认为 5000 毫秒
 */
TBukkitChannelTask task = TBukkitChannelTask.createTask(10000L);

// 设置任务的处理频道
task.channel(TabooLibBukkit.getInst().getBukkitChannel());
```

