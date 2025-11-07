# xiaojie-gui

## 这是一个什么插件

xiaojie-gui 是一个使用 Kotlin 编写的 Skript 拓展(Addon), 设计目标是为 Skript 提供现代化、功能丰富的 GUI 语法拓展.

本插件参考了业界成熟发包菜单方案 Trmenu 的部分源码, 利用 PacketEvent 监听和发包, 在极端情况下仍可保持良好的性能和稳定性.

我们参考了部分 Skript-gui 语法, 同时保留了部分兼容性, 实现了静态(Bukkit API)和发包(Packet)两种菜单实现方式

## 为什么要编写这个插件

总所周知, Skript 原生编写菜单需要将事件和物品布置分开写, 在较老的 Skript 版本上 GUI 还有可能存在深拷贝导致的不同步问题:

```skript
on load:
    set {_gui} to chest inventory named "test"
    set {_guiForPlayer} to {_gui}
    set slot 1 of {_guiForPlayer} to dirt
    #> 在较老的 Skript 版本上会导致 {_gui} 会被操作
```

另外, 社区中一个常用的 Skript GUI 拓展 [Skript-GUI](https://github.com/APickledWalrus/skript-gui/releases) 的更新及功能性较为欠缺. 

以上两种方式基于 Bukkit API , 在性能上一般会相较基于发包(Packet)的方案更差, 且某些时候可能会存在极端情况的刷物品问题.

最后, 本插件还解决了一些痛点, 如菜单里常见的操作也有快捷操作方法:

- "使用物品填充目标区域"
- "无需向菜单中填充真实物品即可回调" 
- "对于相似布局的翻页布局可直接翻页"

有云：“书不尽言，言不尽意”；故是言之难尽，而试之易知也。以下给出一个 demo ，以望读者能够对本拓展的设计风格有一个大致的了解：

```skript
on load:
    #> -------------
    #> 菜单 Shape
    #> -------------
    add "#########" to {_shape::*}
    add "#AAAAAAA#" to {_shape::*}
    add "#AAAAAAA#" to {_shape::*}
    add "#AAAAAAA#" to {_shape::*}
    add "#AAAAAAA#" to {_shape::*}
    add "##<#x#>##" to {_shape::*}
    create phantom menu with (chest inventory) titled "<white>awa" with layout {_shape::*}:
        #> -------------------
        #> 无需物品的回调执行
        #> -------------------
        when slot 5 in page 0 is clicked:
            send "不要再戳我啦!" to event-player
        #> ------
        #> 翻页
        #> ------
        if {_page} > 1:
            map key "<" to icon paper named "&e上一页" for event-menu:
                turn to page {_page} - 1 for {_p}
        else if {_page} = 1:
            map key "<" to icon gray stained glass pane for event-menu
        if {_page} < {_maxpage}:
            map key ">" to icon paper named "&e下一页" for event-menu:
                turn to page {_page} + 1 for {_p}
        else:
            map key ">" to icon gray stained glass pane for event-menu
        #> -------------------
        #> 使用物品填充目标区域
        #> -------------------
        map key "A" to items {-_allSkull::*} for event-menu:
            set {_teleporter} to "%{_player}%"
            set {_server} to server of vplayer {_teleporter}
            functionawa({_teleporter},{_server})
        map key "x" to icon clock named "&e返回菜单" for event-menu:
            close menu for {_p}
        open menu event-menu to {_p}
```

若需寻求更多例子，请移步语法介绍；如果遇到与预期不相符的表现或新的功能需求, 可以提出 Issue.