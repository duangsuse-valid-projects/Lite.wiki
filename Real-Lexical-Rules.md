### Real lexical rules

#### Token type

##### Value token

- TRUE keyword `true`
- FALSE keyword `false`
- NIL keyword `nil`
- STRING value " data "

String syntax sugar:
- "Left${expression}Right" Left +:add (:lparen expression tokens ):rparen +:add Right
- "Left$label Right" Left + identifier(label) + Right

- QUOTE value ' data '