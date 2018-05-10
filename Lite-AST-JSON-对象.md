### Lite AST JSON 序列化方式 [测试解析](https://ohmlang.github.io/editor/#ca3aae7d3a44999d72acd0c0e2d7750d) ~~[测试 ASTDump](//unavaliable.org)~~

#### 前言：为什么要支持 AST 的 JSON 序列化

最重要的理由是 __Lite__ 目前使用 __ohm.js__ 作为自己的解析器，而在 _Java_ 和 _JavaScript_ 之间使用 __Android WebView__ 只能找到传递字符串的方法，选择一个序列化方法来传递语法树数据结构是最好的解决方案，__JSON__ 作为 _JavaScript_ 内建的序列化方式，是 __Lite AST__ 最好的序列化选择

其他的理由可能是使用 JSON 能 __提高已转换脚本的加载速度__ ，以及进一步 __模块化解释器和缩减不必要的体积__ ，另外还有 _ohm.js_ 的匹配结果和真正的 _AST_ 还有出入，需要再次处理以构建真正的 _Lite AST_

#### 字段命名风格

`snake_case`

包含一组数据的，不使用复数形式，尽可能不使用缩写

#### AST 数据结构

__node__ 数据结构应该包含 __type, ~~source, line, column~~, position__ 字段，也就是说每个 AST 树节点都有自己的 __类型/载入文件/行/列号信息__

#### 在 Lite 1.1 完成设计时, AST 树的组成成分（继承了 LiteNode 类）：

+ compstmt: __(node[])child_node__
+ block: __(string)block_type, (string[])arg_name, (compstmt)body__
> block type can be __toplev, brace_block, do_block, def_block, flow_block, loop_block, scope_block__
+ while_loop: __(node)condition, (block)block__
+ scope: __(string)label, (block)block__
+ index_let: __(node)lhs, (node)index, (node)value__
+ index: __(node)lhs, (node)index__
+ if: __(node)condition, (block)branch_if, (elif_branch)branch_elif, (block)branch_else__
> elif_branch: __(node)condition, (block)block__
+ identifier: __(boolean)is_local, (string)label__
+ for_loop: __(identifier)variable, (node)expression, (block)block__
+ def: __(identifier)label, (block)block___
+ call: __(string)call_type, (node)target, (node[])args__
> call type can be __call, index, dot_operator, call_implicit, identifier__
+ assign: __(identifier)label, (node)value__
+ binary: __(node)lhs, (string)operator, (node)rhs__
> binary operators: __| or in & and < > <= >= != == !== === << to + - * / % ** :: as__
+ unary: __(node)lhs, (string)operator__
> unary operators: __unary- ! ++ --__
+ list: __(node[])initializer__
+ table: __(kv_pair)initializer__
> kv_pair: __(string)key, (node)value__
+ value: __(object)value__
> value can be __true, false, nil, number, string__
+ arrow: __(node)lhs, (string)rhs, (node)value__
+ return: __(node)value__

+ break
+ next
+ import: __(string)data__
+ require: __(string)data__

#### 范例

```ruby
@a = 2
b = "Hello"
System.out.println b
```

```json
{
  "type": "block",
  "file": "example.lite",
  "line": 0,
  "column": 0,
  "block_type": "toplevel",
  "arg_name": [],
  "child_node": [
    {
      "type": "assign",
      // debugging field ommited
      "label": { type: "identifier", is_local: true, label: "a" },
      "value": { type: "value", value: 2 }
    },
    {
      "type": "assign",
      // debugging field ommited
      "label": { type: "identifier", is_local: false, label: "b" },
      "value": { type: "value", value: "Hello" }
    },
    {
      "type": "call",
      "call_type": "call_easy",
      "target": {
        {
          "type": "call",
          "call_type": "call_index",
          "target": {
            {
              "type": "call",
              "call_type": "call_index",
              "target": {
                { "type": "call", "call_type": "identifier", "target": { "type": "identifier", "is_local": false, "label": "System" }, "args": null }
              },
              "args": [ {type: "identifier", is_local: false, label: "out"} ]
            }
          },
          "args": [ {type: "identifier", is_local: false, label: "out"} ]
        }
      },
      "args": [ {type: "identifier", is_local: false, label: "b"} ]
    }
  ]
}
```
