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
4.在二维空间中有许多球形的气球。对于每个气球，提供的输入是水平方向上，气球直径的开始和结束坐标。由于它是水平的，所以y坐标并不重要，因此只要知道开始和结束的x坐标就足够了。开始坐标总是小于结束坐标。平面内最多存在104个气球。

一支弓箭可以沿着x轴从不同点完全垂直地射出。在坐标x处射出一支箭，若有一个气球的直径的开始和结束坐标为 xstart，xend， 且满足  xstart ≤ x ≤ xend，则该气球会被引爆。可以射出的弓箭的数量没有限制。 弓箭一旦被射出之后，可以无限地前进。我们想找到使得所有气球全部被引爆，所需的弓箭的最小数量。

Example:
```
输入:
[[10,16], [2,8], [1,6], [7,12]]

输出:
2

解释:
对于该样例，我们可以在x = 6（射爆[2,8],[1,6]两个气球）和 x = 11（射爆另外两个气球）。
```
思路：把气球位置按左坐标递增排序，若左坐标相同，按右坐标递增排序。由于每一个气球最后都会被射中，因此可以考虑最靠左的气球被射中的情况下，最多还有哪些气球能一起被射中。当着一根箭射完后，把被射中的气球拿掉，开始下一个循环。
```
import java.util.LinkedList;
class Solution {
    public int findMinArrowShots(int[][] points) {
		LinkedList<int[]> list=new LinkedList<>();
		for(int[] x:points) {
			list.add(x);
		}
        //将球坐标排序
		list.sort(new Comparator<int[]>() {
            
			@Override
			public int compare(int[] a, int[] b) {
				// TODO Auto-generated method stub
				if(a[0]<b[0]) {
					return -1;
				}
				if(a[0]>b[0]) {
					return 1;
				}
				if(a[0]==b[0]) {
					if(a[1]<b[1]) {
						return -1;
					}
					if(a[1]>b[1]) {
						return 1;
					}
				}
				return 0;
			}
		});
        //记录箭的根数
		int count=0;
		while(list.size()!=0) {
			int current=list.pollFirst()[1];
			count++;
			if(list.size()==0) {
				break;
			}
            //若下一个气球能被射中第一个气球的箭射中，就把他拿掉，并且检查右边界是不是比这根箭射中的上一个气球的小，是的话更新右边界
			while(list.peekFirst()[0]<=current) {
				if(current>list.peekFirst()[1]) {
					current=list.peekFirst()[1];
				}
				list.pollFirst();
				if(list.size()==0) {
					break;
				}
			}
			
		}
		return count;
	}
}
```
