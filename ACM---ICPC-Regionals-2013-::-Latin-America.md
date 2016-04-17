# Preface
[Contest](http://acm.hust.edu.cn/vjudge/contest/view.action?cid=113287)  
[Homepage&Testdata](http://maratona.ime.usp.br/hist/2013/primeira-fase/)  
LA6525~6534
# A
把每行和每列中被士兵隔绝开的段当做点，相交处当做边，求最大匹配。类似于UVA11419。
# B
因为子串长只有5，先暴力跑出母串的每个位置开始是否可以case-insensitive地匹配和可以匹配时case-mismatch的个数，用线段树维护区间是否被翻转，以区间[l,r]中的位置开头的匹配成功子串中case-mismatch的最大个数和最小个数，那么区间翻转就是用字串长分别减去区间这个最大和最小个数，再交换。留下的问题是区间的边缘被完整匹配的位置只会部分地被翻转，所以可以暴力地单点逐个修改区间边缘元素的信息。
# D
建立Dominator Tree即可。
# G
用单调栈维护最近的比当前高的山峰，判断两点之间的最小值是否满足条件。
