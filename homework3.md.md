# 習題 3 -- 請選擇下列的任一個搜尋問題實作

1. [[老鼠走迷宮](https://github.com/ccc111b/py2cs/blob/master/03-%E4%BA%BA%E5%B7%A5%E6%99%BA%E6%85%A7/02-%E6%90%9C%E5%B0%8B/Q1-mouse/%E7%BF%92%E9%A1%8C%EF%BC%9A%E4%BB%A5%E6%B7%B1%E5%BA%A6%E5%84%AA%E5%85%88%E6%90%9C%E5%B0%8B%E8%A7%A3%E6%B1%BA%E8%80%81%E9%BC%A0%E8%B5%B0%E8%BF%B7%E5%AE%AE%E5%95%8F%E9%A1%8C.md)](https://github.com/ccc111b/py2cs/blob/master/03-人工智慧/02-搜尋/Q1-mouse/習題：以深度優先搜尋解決老鼠走迷宮問題.md)

```
#include<iostream>
#include<queue>
#include<vector>

/* input
6 8
********
** * ***
.    ***
* ******
*     **
***** **
*/

// adjacent
int offset[5] = {0,1, 0, -1,0};


void PrintStep(std::vector<std::vector<char>>& v){
    std::cout << "-----------------------" << std::endl;
    for(std::vector<char>  row : v){
        for(char element : row){
            std::cout << element;
        }
        std::cout << std::endl;
    }
}

int main(){

    int x,y;
    int n , m;

    std::cin >> n >> m;
    getchar();
    std::vector<std::vector<char>> v(n,std::vector<char>(m));
    for(int i = 0 ; i < n ; i++){
        for(int j = 0 ; j < m ; j++){
            v[i][j] = getchar();
            if(v[i][j] == '.'){
                x = i;
                y = j;
            }
        }
        getchar();
    }
    bool isExit = false;
    std::pair<int,int> exitPos;
    std::queue<std::pair<int,int>> q;
    int step = 0;
    q.emplace(x,y);
    while(!q.empty()){
        int s = q.size();
        step++;
        for(int i = 0 ; i < s ; i++){
            auto [curX, curY] = q.front();
            q.pop();

            for(int j = 1 ; j < 5 ; j++){
                int nextX = curX + offset[j-1] ,  nextY = curY + offset[j];
                //out of borader
                if(nextX < 0 || nextX > n - 1 || nextY < 0 || nextY > m - 1)    continue;

                //can work
                if(v[nextX][nextY] == ' '){
                    //exit
                    if(nextX == 0 || nextX == n - 1 || nextY == 0 || nextY == m - 1){
                        isExit = true;
                        exitPos = std::make_pair(nextX,nextY);
                        break;
                    }
                    q.emplace(nextX,nextY);
                    v[nextX][nextY] = '.';
                }
            }
            PrintStep(v);
            if(isExit)  break;
        }
        if(isExit)  break;
    }

    std::cout << "step: " << step << " position: x " << exitPos.first << " y " << exitPos.second << std::endl;
}

```