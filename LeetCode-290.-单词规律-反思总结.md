# 题目复述
给定一种规律 pattern 和一个字符串 str ，判断 str 是否遵循相同的规律。

这里的 遵循 指完全匹配，例如， pattern 里的每个字母和字符串 str 中的每个非空单词之间存在着双向连接的对应规律。

示例1:
```
输入: pattern = "abba", str = "dog cat cat dog"
输出: true
```

示例 2:
```
输入:pattern = "abba", str = "dog cat cat fish"
输出: false
```
示例 3:
```
输入: pattern = "aaaa", str = "dog cat cat dog"
输出: false
```
示例 4:
```
输入: pattern = "abba", str = "dog dog dog dog"
输出: false
```
说明:
你可以假设 pattern 只包含小写字母， str 包含了由单个空格分隔的小写字母。    

来源：力扣（LeetCode）
链接：https://leetcode-cn.com/problems/word-pattern
著作权归领扣网络所有。商业转载请联系官方授权，非商业转载请注明出处。
### 错因总结
个人思路大纲是没有问题的，错在细节处理
### 思路归纳
从题目中看出，该题目和LeetCode 205 同构字符串  极其相似，只不过其中一个变为单词串。  
总体想法就是逐个比较单词和字母，观察该单词和字母在各自集合里第一次出现的位置是否相同即可。
### 错误复现
1、
```C++
class Solution {
public:
    bool wordPattern(string pattern, string str) {
        	int tmp = 0,loc = -1;

	unordered_map<string, char> rec;

	for (unsigned int i = 0; i < str.size(); i++)
	{

		if (str[i] == ' ')
		{
			string tmpS = str.substr(tmp, i - tmp);
			loc++;

			if ((unsigned int)loc > pattern.size())
				return false;

			if( rec.find(tmpS) == rec.end())
				rec.insert(pair<string, char>(tmpS, pattern[loc]));
			else if(rec.find(tmpS)->second != pattern[loc])
			{
				return false;
			}

			tmp = i;
		}
	}

	return true;
    }
};
```
上面为第一次提交答案，错误主体在于将理解的字母-单词一对一的关系，编写成字母-单词，多对一的关系，这是因为map只有一个键值，后面的不是唯一所属，导致解答错误。  
### 错例如下：  
“abba”   “dog cat cat fish”,当处理到fish时，判定语句`if( rec.find(tmpS) == rec.end())`成功，将fish再次和‘a’对应起来，尽管此时‘a’已经和dog对应。
* 程序中另一个小错误在于字符串分割时，仅仅判定‘ ’的存在，此时结尾为'\0'就导致无法判断最后一个单词。因此也需要修改。  
* 还有一个错误在于，字符串分割起点'tmp = 0'，第一次执行到‘ ’时，会计算dog的长度，结果为`3-0`,此时截取单词为`dog`,当到第二个空格时，截取部分会包含第一个空格，因此，语句`tmp = i;`需要修改为`tmp = i+1`;

# 正确解答
```C++
	int tmp = 0, loc = -1;

	unordered_map<string, int> rec;

	for (unsigned int i = 0; i <= str.size(); i++)
	{

		if (str[i] == ' ' || str[i] == '\0')
		{
			string tmpS = str.substr(tmp, i - tmp);
			loc++;

			if (rec.find(tmpS) == rec.end())
				rec.insert(pair<string, int>(tmpS, loc));


			int test = rec.find(tmpS)->second;
			int test2 = pattern.find_first_of(pattern[loc]);

			if (rec.find(tmpS)->second != pattern.find_first_of(pattern[loc]))
				return false;
			

			tmp = i + 1;
		}
	}
	if (loc != pattern.size() - 1)
		return false;

	return true;
```
