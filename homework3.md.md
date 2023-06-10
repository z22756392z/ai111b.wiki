# 習題 3 -- 請選擇下列的任一個搜尋問題實作

1. [[老鼠走迷宮](https://github.com/ccc111b/py2cs/blob/master/03-%E4%BA%BA%E5%B7%A5%E6%99%BA%E6%85%A7/02-%E6%90%9C%E5%B0%8B/Q1-mouse/%E7%BF%92%E9%A1%8C%EF%BC%9A%E4%BB%A5%E6%B7%B1%E5%BA%A6%E5%84%AA%E5%85%88%E6%90%9C%E5%B0%8B%E8%A7%A3%E6%B1%BA%E8%80%81%E9%BC%A0%E8%B5%B0%E8%BF%B7%E5%AE%AE%E5%95%8F%E9%A1%8C.md)](https://github.com/ccc111b/py2cs/blob/master/03-人工智慧/02-搜尋/Q1-mouse/習題：以深度優先搜尋解決老鼠走迷宮問題.md)

```
#include <iostream>
#include<vector>
#include<string>
#include<queue>


int offset[5] = {0, -1, 0, 1, 0};

int printMap(const std::vector<std::string>& mp){
    std::cout << std::endl;
    for(int i = 0 ; i < mp.size() ; i++){
        std::cout << mp[i] << std::endl;
    }
}

int solve(std::vector<std::string>& mp, const std::pair<int,int>& startingPos){
    int n = mp.size(), m = mp[0].size();

    std::queue<std::pair<int, int>> q;

    q.push(startingPos);

    int step = 0;
    while(!q.empty()){

        int cunt = q.size();

        step += 1;
        printMap(mp);
        //each step
        while(cunt--){
            auto [y, x] = q.front(); q.pop();

            // adjacent
            for(int i = 1 ; i < 5; i++){
                int curY = y + offset[i-1], curX = x + offset[i];

                // is at the boundary
                if (curY == n - 1 || curY == 0 || curX == m - 1 || curX == 0){
                    if(mp[curY][curX] == '.'){// not dead end
                        return step + 1;
                    }
                }else{

                    if(mp[curY][curX] == '.'){ // walkable
                        mp[curY][curX] = 'm';
                        q.emplace(curY, curX);
                    }
                }
            }
        }
    }

    return -1;
}


int main(){
    std::vector<std::string> mp{
        "########",
        "#....###",
        "##.....#",
        "#..#.###",
        "#.##..m#",
        "#.######",
    };

    int mouseY = 4, mouseX = 6;

    int escaping_step = solve(mp, std::make_pair(mouseY, mouseX));

    if (escaping_step == -1){
        std::cout << "Can not escape" << std::endl;
    }else{
        if(escaping_step == 1){
            std::cout << "Escaped: " << escaping_step << " step" << std::endl;
        }else{
            std::cout << "Escaped: " << escaping_step << " steps" << std::endl;
        }
    }
}


```