1.实现 int sqrt(int x) 函数。

计算并返回 x 的平方根，其中 x 是非负整数。

由于返回类型是整数，结果只保留整数的部分，小数部分将被舍去。

示例 1:

输入: 4
输出: 2
示例 2:

输入: 8
输出: 2
说明: 8 的平方根是 2.82842..., 
     由于返回类型是整数，小数部分将被舍去。
```
class Solution {
    public int mySqrt(int x) {
        return sqrtHelper(0,x,x);
    }
    public int sqrtHelper(long l,long mid2,int x){
        long mid=(l+mid2)/2;
        if(mid*mid==x||(mid*mid<x)&&((mid+1)*(mid+1)>x)){
            return (int) mid;
        }
        if(mid*mid<x){	
            return sqrtHelper(mid+1,mid2,x);
        }
        else {
            return sqrtHelper(l,mid,x);
        }
    }
}
```

2.你总共有 n 枚硬币，你需要将它们摆成一个阶梯形状，第 k 行就必须正好有 k 枚硬币。

给定一个数字 n，找出可形成完整阶梯行的总行数。

n 是一个非负整数，并且在32位有符号整型的范围内。

示例 1:

n = 5

硬币可排列成以下几行:
¤
¤ ¤
¤ ¤

因为第三行不完整，所以返回
```
class Solution {
    public int arrangeCoins(int n) {
        if(n==0){
            return 0;
        }
        if(n==1){
            return 1;
        }
        if(n==2){
            return 1;
        }
        long sum=3;
        int count=2;
        int currentLevelNum=0;
        while(sum<n){
            count++;
            currentLevelNum=count;
            sum=sum+currentLevelNum;
            if(sum>n){
                return count-1;
            }
            
        }
        return count;
    }
}
```
3.给定一个只包含整数的有序数组，每个元素都会出现两次，唯有一个数只会出现一次，找出这个数。

示例 1:

输入: [1,1,2,3,3,4,4,8,8]
输出: 2
```
class Solution {
    public int singleNonDuplicate(int[] nums) {
        int n=0;
        for(int i:nums){
            n=n^i;
        }
        return n;
    }
}
```

