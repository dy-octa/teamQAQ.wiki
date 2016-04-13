# Preface
[Contest](http://code.hdu.edu.cn/vcontest/vtl/problemlist/showproblemlist/vtlid/6691)
# A
由于V_i>0，对每个前缀和Sum_i，若元素1~i组成了最终的回文序列中的若干个元素，就可以找到唯一的后缀和与之相等的SumR_j，使得元素j~n与1~i对称。因此使用dp，f[i]表示将元素1~i组成了最终回文序列中若干个元素的最小代价，转移方式是枚举1<=j<i，将元素j+1~i合并在一起，计算元素j+1~i和与之对称的子串消耗的代价。
