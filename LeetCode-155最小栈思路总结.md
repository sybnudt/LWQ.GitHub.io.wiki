
# 原题
设计一个支持 push，pop，top 操作，并能在常数时间内检索到最小元素的栈。

* push(x) -- 将元素 x 推入栈中。
* pop() -- 删除栈顶的元素。
* top() -- 获取栈顶元素。
* getMin() -- 检索栈中的最小元素

来源：力扣（LeetCode）
链接：https://leetcode-cn.com/problems/min-stack

# 1、总体思路
使用辅助栈，即创建两个栈，一个用来存储最小值相关数据（min_stack），一个用来存储基本类型的栈(stack)。