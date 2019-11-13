## vector简介
vector是C++标准模板库中的部分内容，中文偶尔译作“容器”，但并不准确。它是一个多功能的，能够操作多种数据结构和算法的模板类和函数库。vector之所以被认为是一个容器，是因为它能够像容器一样存放各种类型的对象，简单地说，vector是一个能够存放任意类型的动态数组，能够增加和压缩数据。
### 头文件
`#include <vector>` 
### 命名空间
`using namespace std;`
### 常用函数
```C++
//构造函数

std::vector<int> v0;                    // 0. 创建名为v0的vector,尖括号内为该类存储的数据类型

std::vector<int> v1(3);                 //1. 创建一个vector, 包含3个初始元素，且默认值为0；
  
std::vector<int> v2(5, 2);              //2. 创建一个vector，前一个输入参数表示建立空间的大小，后一个表示所有元素设定值

 //3. 创建一个vector,其前3个元素值为1，之后为v2的内存分配器
std::vector<int> v3(3, 1, v2.get_allocator());
	
std::vector<int> v4(v2);                // 4. 创建vector v4 该vector拷贝了v2

// 5. 创建vector v5，该vector拷贝v4的[1,3)部分，注意前闭后开
std::vector<int> v5(v4.begin() + 1, v4.begin() + 3); 

//操作函数
vector<int> test;

test.pushback(1);                       //把1和2压入vector 这样test[0]就是1,test[1]就是2

//插入元素：
test.insert(test.begin()+i,a);          //在第test[i-1]元素前面插入a（也就是第i个元素前面）

//删除元素：
test.erase(test.begin()+2);             //删除第3个元素
test.erase(test.begin()+i,test.end()+j);//删除区间[i,j-1];区间从0开始

//向量的大小
test.size()

//清空
test.clear();





```
