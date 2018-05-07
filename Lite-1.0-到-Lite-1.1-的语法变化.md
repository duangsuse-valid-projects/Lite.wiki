### Lite 1.0 -> 1.1 版本升级 [See Also](https://github.com/duangsuse/Lite/issues/1#issuecomment-386874400)

新版本使用了手写的 Lexer 和 Deflator（为使用缩进的语义添加 __end__ ）

> 使用 PEG.js 作为解析器生成器, 目标是生成序列化 JSON，需要使用的时候让解释器反序列化得到 AST

使用 JavaScript 解析器生成器，使用 Json 在 Java 和 Js 之前交换 AST 数据结构

#### 内部方法调度支持 Lite fallback block

> lay << @text # 这是 Lite 1.1 的语法, AST 解释器的内部隐式方法调用支持内部实现 def LinearLayout$add .....
  内部特殊方法调用支持 Lite fallback

#### Why?

提供了 Lite 的部分运算符重载特性，允许 Lite 拥有更优雅的语法

```ruby
def System.getEnv # Java 这里比较 emmmmm.... 没有用标准的方法名风格
  return System.getenv() # Just an alias of System#getenv

System.env::HOME #=> "/home/dse"
# instead of
System.getEnv::HOME

import android.widget
import android.view
def LinearLayout.add(view)
  self.addView view

def Button.new
  return Button(ctx) # or Button(lite[:ctx])

layout << Button.new
# instead of
layout.addView(Button(ctx))
```
