# mobject class(and Rewrite create transform)

## Father And Son

manimgl中mobject是存在父子关系的，最典型的是`Group`，下面是一个例子：

```python
from manimlib import *


class FatherAndSon(Scene):
		def construct(self):
      	# SVGMobject目前没有做过多研究，现在就是稍微玩玩，不需要带文件后缀，至于寻找路径，需要参考yaml文件
      	bulb = SVGMobject('light_bulb')
      	dot = GlowDot(bulb.get_center())
        bulb = set_color(YELLOW)
        text = Text("Idea").next_to(bulb, DOWN)
        bulb.set_z_index(1) # z方向图层显示，其实本质就是z方向坐标拉了一点
        
        self.play(ShowCreation(bulb), Write(text), Write(axes))
        bulb.add(text) # 设置子对象
        self.play(
        		dot.animate.set_radius(3), # 对于glowdot这个还挺好用
        )
        
        # 一些动画函数
        self.play(
            Group(bulb, dot).animate.shift(RIGHT * 6).set_anim_args(path_arc= - PI / 3),
            self.frame.animate.set_x(6),
            run_time=4,
            rate_func=there_and_back_with_pause
        )
```

> [!Tip]
>
> 注意：`VMobject`的子类只能是`VMobject`

## Create

在画布上创建一个`mobject`有很多方法：

```python
self.add(mob) # 没有动画，对应self.remove()
self.play(FadeIn()) # Fade有很多派生
self.play(GrowFromCenter()) # Grow有很多派生
```

## Rewrite

重写一遍`VMobject Mobject`在一些时候可以节省很多代码，以下是做法：

```python
from manimlib import *


class RosePattern(VMobject):
		def __init__(
    		self,
      	# 给出你想添加的参数
      	radius: float = 2,
      	k: float = 3,
      	theta_range: float = TAU,
      	step_size: float = 0.05
      	# 其他参数保留
      	**kwargs
    )：
    		super().__init__(**kwargs) # 其他属性直接继承自VMobject本身即可
      	self.k = k
        self.radius = radius
        self.step_size = step_size
        
 				theta = np.arange(0, theta_range + step_size, step_size)
        
        # 使用公式计算点坐标（注意：manim里面的坐标默认是Vec3）
        points = [
          [
            	radius * np.cos(k * t) * np.cos(t),
            	radius * np.cos(k * t) * np.sin(t),
            	0
          ] for t in theta
        ]
        
        # 使用VMobjct的平滑创建曲线函数来创建图像对象
        self.set_points_smoothly(points)
```



> [!Tip]
>
> 关于`class`的一些回忆：
>
> 使用`self.k = k`是为了将`__init__`方法的参数变为实例属性，这样就可以在整个类里面使用这个属性
>
> 而`super()`函数会返回一个父类对象，然后使用`__init__`来调用父类的初始化函数，再把其他投入的参数字典解包，以供初始化

## Transform

这里需要注意一个事情，就是`Transform`类有一个属性叫`replace_mobject_with_target_in_scene`，默认是false，具体用法如下：

```python
mob1 = Dot()
mob2 = Circle()

self.play(Transform(mob1, mob2))
'''
这样，之后mob1会取代mob2，所有对mob1的操作都是在目前mob2已有属性上的操作
这中现象的原因便是 replace_mobject_with_target_in_scene = False
这个属性不能自己设置为参数（如果你愿意可以改一下源代码）
如果想使之为True，可以使用封装好的ReplaceTransform，这样mob1虽然没有从变量中消失，但是画布上你就看不到了
但是后续你对mob1进行修改时，它会闪现到画布上，然后做出相应变化（使用animation类的方法时）
类似的有TransformfromCopy，可以自行阅读源码
'''
```

其他一些`Transform`的特性还没研究，之后会补充吧