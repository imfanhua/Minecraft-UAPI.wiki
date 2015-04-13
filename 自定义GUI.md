UAPI提供了非常方便的自定义GUI的方法。

自定义GUI需要以下规则：
* GuiRule - (RuleManager.addGuiRule())

例子
---
```Java
public class GuiTest extends Gui {

	public GuiTest() {
		super(new GuiTypeChest("Test", 6));
		
		this.addUI(new UIButton(0, 0, new ItemBuilder(160, 5).build()));
	}

}
```

我们围绕这个例子来讲解如何自定义GUI。

首先您需要创建一个继承Gui的类，在构造函数中，您需要传递一个GuiType(下方有详解)。

然后您就可以添加UI了！

打开或关闭GUI
---
```Java
manager.open(gui);
manager.close(gui);
gui.close();
```