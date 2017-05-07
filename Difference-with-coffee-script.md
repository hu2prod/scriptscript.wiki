* `+ a` is not valid syntax. You must write prefix unary operators `+` and `-` with no space to next
  * Reason multiple sences of `a + b`
* `a?b` operator removed. Use `a?:b` syntax `a ?: b` and `a ? : b` are valid too
  * Reason multiple sences of `a ? b:c`
* `a?b:c` ternary operator is available. But
  * You can't use it multiline (use if-then-else instead)
  * `a? b:c` is invalid because can be understanded in multiple sences
* bracket-less function call with `?` opetator not allowed so `a? b` is not valid. Use `a?(b)`
  * Note that `a?.b c` is still ok
  * Reason multiple sences of `a? b:c`