
# 原题
设计一个支持 push，pop，top 操作，并能在常数时间内检索到最小元素的栈。

* push(x) -- 将元素 x 推入栈中。
* pop() -- 删除栈顶的元素。
* top() -- 获取栈顶元素。
* getMin() -- 检索栈中的最小元素

来源：力扣（LeetCode）
链接：https://leetcode-cn.com/problems/min-stack

# 1、总体思路
使用辅助栈，即创建两个栈，一个用来存储最小值相关数据（min_stack），一个用来存储基本类型的栈(stack)。执行push操作时，同时把最小值相关数据存储到相应位置。执行pop操作时，同时处理min_stack，执行返回最小值时，直接返回min_stack相关数据。
# 2、最初实现方法及思路
### Min_Stack.h
```
#include <vector>

using namespace std; 

class MinStack
{
public:

	MinStack();

	void push(int x);
	void pop();
	int top();
	int getMin();
	
	vector<int> res = {};
	vector<int> m_order = {};

};```
### Min_Stack.cpp
```
#include "MinStack.h"

MinStack::MinStack(){}

void MinStack::push(int x)
{
	this->res.push_back(x);

	if (this->m_order.empty())
		this->m_order.push_back(0);
	else
	{
		int i = res.size() - 2;

		while (i >= 0 && x > this->res[m_order[i]])
			i--;

		this->m_order.insert(this->m_order.begin() + (i + 1), this->res.size() - 1);
	}
}

void MinStack::pop()
{
	int tmp = this->res.size() - 1;
	int i = tmp;
	while (this->m_order[i] != tmp)
		i--;

	this->m_order.erase(this->m_order.begin() + i);

	this->res.pop_back();

}

int MinStack::top()
{
	return this->res.back();
}
int MinStack::getMin()
{
	return this->res[this->m_order.back()];
}
```
