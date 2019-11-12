# 原题描述
给定一个整数 n，返回 n! 结果尾数中零的数量。

示例 1:

输入: 3
输出: 0
解释: 3! = 6, 尾数中没有零。
示例 2:

输入: 5
输出: 1
解释: 5! = 120, 尾数中有 1 个零.
说明: 你算法的时间复杂度应为 O(log n) 。

来源：力扣（LeetCode）
链接：https://leetcode-cn.com/problems/factorial-trailing-zeroes
著作权归领扣网络所有。商业转载请联系官方授权，非商业转载请注明出处。
# 思路分析
因为是阶乘，因此需要分析<=n的全部数据，考虑到`2 * 5 = 10`，并且偶数总能产生`2`（即以`2`作为因子）,因此能够产生`5`（即以`5`作为因子）的数在数量上要远小于偶数。
综上：只要找出`<=n`的全部数字中包含5的数量即可。
### 注意：
25是5的次幂，他能够产生两个5，所以在编程时应考虑到此情况，还有，int型测试数据往往会考察溢出处理，也需要变成考虑。
源码如下：
```C++
class Solution {
public:
    int trailingZeroes(int n) {
	int res = 0;
	for (int i = 1; i <= n / 5; i++)
	{
		int tmp = i;

		while (tmp % 5 == 0 && tmp != 0)
		{
			tmp = tmp / 5;
			res++;
		}

		res++;

	}

	return res;
    }
};
```
### 错误分析
* 上面的for语句中判断条件最开始写作`i * 5 <= n`，这样在n接近INT_MAX时`i*5`会发生溢出情况,由此改做`i <= n / 5`.
* 之前还想用地柜解决问题，即`return res + trailingZeros(n-1) `，但会发生栈溢出`（stack overflow）`错误，这是因为接近INT_MAX时，有将近千万的数据，递归会将其全部存储，系统的堆内存基本不够。由此不适合普通的递归解法。
# 大神思路学习
* N!有多少个后缀0，即N!有多少个质因数5。
* N!有多少个质因数5，即N可以划分成多少组5个数字一组，加上划分成多少组25个数字一组，加上划分多少组成125个数字一组，等等。即Ans = N/5 + N/(5^2) + N/(5^3) + ...
* Ans = N/5 + N/(5^2) + N/(5^3) + ... = ((N / 5) / 5) / 5 /...
* 最终算法复杂度为O(logN)，代码如下
```C++
class Solution {
public:
	int trailingZeroes(int n) {
		unsigned int nCount = 0;
		while (n) {
			nCount += (n / 5);
			n /= 5;
		}
		return nCount;
	}
};

```
作者：ronhou
链接：https://leetcode-cn.com/problems/factorial-trailing-zeroes/solution/q172-factorial-trailing-zeroes-by-ronhou/
来源：力扣（LeetCode）
著作权归作者所有。商业转载请联系作者获得授权，非商业转载请注明出处。