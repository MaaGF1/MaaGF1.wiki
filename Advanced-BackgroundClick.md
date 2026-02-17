# 后台点击

&emsp;&emsp;本篇文章用于讲解在 [258] 与 [265] 中介绍的后台点击功能。

## 一、技术原理

&emsp;&emsp;在某些使用Unity开发的引擎，例如《少女前线》中，`PostMessage`和`SendMessage`一类的后台输入方法无法使用，只能使用抢占用户鼠标的`SendInput`。这是由于Uity引擎在校验鼠标的点击事件`WM_LBUTTON`时，需要通过`GetCursorPos`或`ScreenToClient`验证物理鼠标的位置。如果鼠标的位置不在UI的上方，那么游戏就不会接受这个事件。

> 一个典型的验证方法是：在游戏窗口中的某个UI1上方**按下**鼠标，将鼠标移动到游戏窗口中的另一个UI2位置上**松开鼠标**，这时会发现：游戏既没有触发UI1的事件，也没有触发游戏UI2的事件。

## 二、解决方法

&emsp;&emsp;本仓库在 [258] 中提出了一种通过hook `user32.dll`中`ScreenToClient`的方法来欺骗游戏的后台方案，这里不做赘述。

&emsp;&emsp;同时，在 [265] 引入了一个Python程序与MaaFramework的`PostMessage`修复，使得`-Luna`后缀的MaaGF1可以默认以后台的方式执行点击事件。

## 三、如何使用

1. 下载带有`-Luna`后缀的`MaaGF1`；或者使用 [MaaGF1/MaaFw] 替换默认的 [MaaXYZ/MaaFw]；
2. 运行游戏；
3. 调用`tools/hack/luna`下的Python程序：
    ```bash
    # install frida-tools first
    pip install frida-tools
    # go to luna cwd
    cd tools/hack/luna/
    # run main.py
    python main.py
    # Note: If inject fail by Error 0x00005, restart Game (YMFM)
    ```
4. 运行`MaaGF1`(如果已经启用了，可以选择`MaaGF1`右上方的`连接-寻找窗口`重新扫描并加载`MaaFw`)；
5. 在设置中将输入方式替换为`PostMessage`即可(`Luna`版本默认使用`PostMessage`)。

额外地：

1. 如果MaaFW一直Focus游戏窗口，可以通过寻找一个`input area`来提高系统的Focus优先级，从而取消对游戏的Focus：

> 例如，在启用任务后，可以在浏览器输入框中输入一些文字。

[258]: https://github.com/MaaGF1/MaaGF1/pull/258
[265]: https://github.com/MaaGF1/MaaGF1/pull/265
[MaaGF1/MaaFw]: https://github.com/MaaGF1/MaaFramework
[MaaXYZ/MaaFw]: https://github.com/MaaXYZ/MaaFramework