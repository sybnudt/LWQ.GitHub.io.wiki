# 原题
设计一个支持 push，pop，top 操作，并能在常数时间内检索到最小元素的栈。

* push(x) -- 将元素 x 推入栈中。
* pop() -- 删除栈顶的元素。
* top() -- 获取栈顶元素。
* getMin() -- 检索栈中的最小元素

来源：力扣（LeetCode）
链接：https://leetcode-cn.com/problems/min-stack

```C++
class MinStack {
public:
    /** initialize your data structure here. */
    MinStack() {
        
    }
    
    void push(int x) {
        
    }
    
    void pop() {
        
    }
    
    int top() {
        
    }
    
    int getMin() {
        
    }
};

/**
 * Your MinStack object will be instantiated and called as such:
 * MinStack* obj = new MinStack();
 * obj->push(x);
 * obj->pop();
 * int param_3 = obj->top();
 * int param_4 = obj->getMin();
 */
```

# 1、总体思路
利用vector实现，使用辅助栈，即创建两个栈，一个用来存储最小值相关数据（min_stack），一个用来存储基本类型的栈(stack)。执行push操作时，同时把最小值相关数据存储到相应位置。执行pop操作时，同时处理min_stack，执行返回最小值时，直接返回min_stack相关数据。
# 2、最初实现方法及思路
## 思路
创建辅助栈`m_order`存储基础栈`res`最小值的下标。
每次执行`Push`操作时，先入栈`res`，之后检测`m_order`顺序，将新入栈元素的下标根据大小排序插入到`m_order`对应位置中。
执行`pop`操作时，出栈`res`，同时寻找出栈元素在`m_order`中的顺序，删除该元素。
执行`top`操作，直接`return res.back()`。
执行`getMin`，寻找`m_order`栈顶元素，返回该元素作为下标时`res`的值。
源码如下：
### Min_Stack.h
```C++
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

};
```
### Min_Stack.cpp
```C++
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
执行结果如下：  
![](https://raw.githubusercontent.com/sybnudt/LWQ.GitHub.io/master/Github%E5%9B%BE%E7%89%87/1573452945(1).jpg)

# 3、实现基础改进方案
上面使用vector作为实现基础，但执行插入删除操作时，vector实现效率较低，由此可以使用链表改善算法时间
# 4、算法思路改进方案
之前辅助栈存储了大量无效数据，具体例子：在依次存储1、2、1三个数字时，假使最后的“1”已被弹出，此时，栈的最小值依然为“1”，因为“2”在第一个“1”的后面，一定会比“1”晚弹出。具体动画演示如下：
![](https://pic.leetcode-cn.com/28724fa9f92b6952f7fdaf8760edd1dea850b137c22df28751f1cdd4d2680992-155.gif)
# 5、大神思路（只使用一个栈）
具体想法，每一次执行push操作时，**进行两次入栈，第一次入栈此元素，第二次入栈此时栈中最小的元素**；执行pop操作与之相对。该方法即既可使用数组vector也可使用链表ListNode.
### 代码详情
```C++
class MinStack {
public:
    /** initialize your data structure here. */
    MinStack() {
        
    }
    
    void push(int x) {
        	if (this->res.empty() || x < this->res.back()) 
	{
		this->res.push_back(x);
		this->res.push_back(x);
	}
	else
	{
		int tmp = this->res.back();
		this->res.push_back(x);
		this->res.push_back(tmp);
	}
    }
    
    void pop() {
        	if (this->res.empty())
		return;

	this->res.pop_back();
	this->res.pop_back();
    }
    
    int top() {
       return this->res[this->res.size()-2];
    }
    
    int getMin() {
        return this->res.back();
    }
    vector<int> res = {};
};

/**
 * Your MinStack object will be instantiated and called as such:
 * MinStack* obj = new MinStack();
 * obj->push(x);
 * obj->pop();
 * int param_3 = obj->top();
 * int param_4 = obj->getMin();
 */
```
执行结果如图：  
![](https://raw.githubusercontent.com/sybnudt/LWQ.GitHub.io/master/Github%E5%9B%BE%E7%89%87/1573452836(1).jpg)




