``1 汉诺塔
相传在[古印度](https://link.zhihu.com/?target=https%3A//baike.baidu.com/item/%25E5%258F%25A4%25E5%258D%25B0%25E5%25BA%25A6)圣庙中，有一种被称为汉诺塔(Hanoi)的游戏。该游戏是在一块铜板装置上，有三根杆(编号A、B、C)，在A杆自下而上、由大到小按顺序放置64个金盘(如下图)。游戏的目标：把A杆上的金盘全部移到C杆上，并仍保持原有顺序叠好。操作规则：每次只能移动一个盘子，并且在移动过程中三根杆上都始终保持大盘在下，小盘在上，操作过程中盘子可以置于A、B、C任一杆上。

#include<iostream>
using namespace std;
//move n poles from a to c via b 
//max number cards at bottom 
int ans =0;
int hanoi(int x, char a, char b, char c){
    if (x ==1) {
	    ans++;
        cout<<"NO "<<x<<" "<<a<<"----" <<c<<endl;
        return 0;
    }
    hanoi(x-1,a,c,b);
    ans++;
    cout<<"NO "<<x<<" "<<a<<"----" <<c<<endl;
    hanoi(x-1,b,a,c);
    return 0;
}
int main(){
  int key;
  cin>>key;
  hanoi(key,'A','B','C');
  cout<<ans<<endl;
  
}
https://zhuanlan.zhihu.com/p/60175949

2. https://zhuanlan.zhihu.com/p/248196495