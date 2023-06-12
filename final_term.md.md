**Seam Carving實作和邊緣偵測皆為[computational-thinking/seam_carving.jl at 68e5631f5658d779482aa546f8d324ad2b426b27 · mitmath/computational-thinking · GitHub](https://github.com/mitmath/computational-thinking/blob/68e5631f5658d779482aa546f8d324ad2b426b27/lecture_notebooks/seam_carving.jl)上的及chatgpt提供的**



## 來源

### 參考

[(41) Seam Carving | Week 2 | 18.S191 MIT Fall 2020 | Grant Sanderson - YouTube](https://www.youtube.com/watch?v=rpB6zQNsbQU&list=PLZHQObOWTQDMp_VZelDYjka8tnXNpXhzJ&index=2)

[computational-thinking/seam_carving.jl at 68e5631f5658d779482aa546f8d324ad2b426b27 · mitmath/computational-thinking · GitHub](https://github.com/mitmath/computational-thinking/blob/68e5631f5658d779482aa546f8d324ad2b426b27/lecture_notebooks/seam_carving.jl)

[seamcarving.pdf (tue.nl)](https://www.win.tue.nl/~wstahw/edu/2IV05/seamcarving.pdf)

### 套件

[ocornut/imgui: Dear ImGui: Bloat-free Graphical User interface for C++ with minimal dependencies (github.com)](https://github.com/ocornut/imgui)

[g-truc/glm: OpenGL Mathematics (GLM) (github.com)](https://github.com/g-truc/glm)

[stb/stb_image.h at master · nothings/stb · GitHub](https://github.com/nothings/stb/blob/master/stb_image.h)

### 圖片

[squirrels jpg - Bing images](https://www.bing.com/images/search?view=detailV2&ccid=wJMqH9al&id=70B7301E1A3C030CDE51D051A6A9BA81AC1F98C1&thid=OIP.wJMqH9al-2LgrTM30A89KAHaE7&mediaurl=https%3a%2f%2fth.bing.com%2fth%2fid%2fR.c0932a1fd6a5fb62e0ad3337d00f3d28%3frik%3dwZgfrIG6qaZR0A%26riu%3dhttp%3a%2f%2fi72.servimg.com%2fu%2ff72%2f11%2f02%2f22%2f92%2fdsc_0014.jpg%26ehk%3dyOXWiVGRJoKRsbDKPuiHqRFbWH%2bYn1zfuEhBdWNKJuw%3d%26risl%3d%26pid%3dImgRaw%26r%3d0&exph=532&expw=800&q=squirrels+jpg&simid=608022444522170835&FORM=IRPRST&ck=1D13A65B9DB2D512FA3981201EE889A1&selectedIndex=246&ajaxhist=0&ajaxserp=0)

## Seam Carving 實作

參考自[computational-thinking/seam_carving.jl at 68e5631f5658d779482aa546f8d324ad2b426b27 · mitmath/computational-thinking · GitHub](https://github.com/mitmath/computational-thinking/blob/68e5631f5658d779482aa546f8d324ad2b426b27/lecture_notebooks/seam_carving.jl)

並使用[glm](https://github.com/g-truc/glm)，[imgui](https://github.com/ocornut/imgui)和[stb_image](https://github.com/nothings/stb/blob/master/stb_image.h)在windows作業系統上(使用OpenGL 版本3.3)實作Seam Carving

程式碼:[2Dworld/SeamCarving.cpp at master · z22756392z/2Dworld · GitHub](https://github.com/z22756392z/2Dworld/blob/master/2Dworld/test/SeamCarving.cpp)



本專案主要目的為實作Seam Carving 及 理解背後的原理。

---

Seam Carving 是一種圖像大小調整技術，旨在智能地調整圖像大小，同時保留其重要內容。



以下是Seam Carving過程中主要步驟：

* 能量計算：首先，為輸入圖像計算能量圖。 像素的能量表示它在圖像中的重要性或顯著性。 

* Seam 識別：動態編程算法用於識別要從圖像中移除的最佳接縫。 具有最低能量值的接縫被認為不太重要，可以在不顯著影響視覺內容的情況下將其移除。

* Seam 去除：然後通過簡單地刪除接縫路徑上的像素來去除識別出的接縫。 此過程在保留重要內容的同時減小了圖像大小。

* 圖像調整大小：通過剛剛Seam去除將圖像調整尺寸。



能量計算:

  不同的計算能量的方式，都會改變這個像素在這張圖象的重要程度，進而影響最後Seam Carving的成果。

  在這裡使用的是類似Edge detection algorithms的Sobel operator 去強調像素強度急劇變化的圖像區域，也就是邊緣。

  通過filter對圖像進行卷積來計算，再以平方相加開根號的方式得出對於這個像素，他周圍水平及垂直顏色的變化程度 。

> luminance是基於人眼對不同顏色通道的相對敏感度，只要呈上顏色就是這個像素的亮度。
>
> filter = [[ 0,-0.5,  0],
>
>  			[-0.5, 0,  0.5],
>
>  			[ 0, 0.5,  0]]

```
float SeamCarving::CalculatePixelEnergy(const int x, const int y)
    {
        glm::vec4 luminance(0.2126f, 0.7152f, 0.0722f,1);

        float left = glm::dot(GetBufferColor(x - 1, y), luminance);
        float right = glm::dot(GetBufferColor(x + 1, y), luminance);
        float top = glm::dot(GetBufferColor(x, y - 1), luminance);
        float bottom = glm::dot(GetBufferColor(x, y + 1), luminance);

        float gx = (right - left) * 0.5f;
        float gy = (bottom - top) * 0.5f;

        float energy = std::sqrt(gx * gx + gy * gy);

        return energy;
    }
```



Seam識別:

  是在Seam Carving算法中的一個重要步驟，用於找到從上到下能量消耗最短的路徑。

  舉個例子，假設我們有一個能量地圖，如下所示：

```
[
    [1, 4, 4, 7, 0],
    [0, 0, 0, 5, 9],
    [1, 0, 2, 3, 8],
    [9, 5, 0, 0, 1]
]
```

  我們希望找到從上到下能量消耗最短的路徑。一種可能的方法是使用貪婪法（greedy approach）。

  首先，我們從第一列開始，找到能量值最低的像素，這裡是0。接著，我們依序考慮該像素的下方三個像素：左下角（5）、中下方（9）、右下角（無）。

  在這個例子中，由於我們無法知道0這條路徑下方的能量大小，貪婪解法選擇了能量消耗較大的路徑。這顯然不是最佳解。

  然而，通過觀察，我們發現要找到能量消耗最低的路徑，下方連接的能量是十分重要的，不能僅僅考慮當前像素的能量值。

  為了解決這個問題，我們可以從底部開始，以由下往上的方式進行Seam識別。這樣，我們不需要考慮下方連接的所有能量值，只需要關注當前像素的能量值和

  上方的能量值。

  透過這種由下往上的方式，我們可以選擇當前像素上方三個像素中能量消耗最低的方向，並持續追蹤能量消耗最低的路徑。最終，我們可以得到從上到下能量

  耗最短的Seam。

  在Seam Carving算法的實現中，這個Seam識別的過程通常與動態規劃相結合，以高效地找到能量消耗最低的Seam路徑。

   

  ```
  std::vector<int> SeamCarving::FindLowestEnergySeam()
      {
          std::vector<int> seamIndices;
          std::vector<std::vector<float>> dp(m_height, std::vector<float>(m_width, 0.0f));
  
          // Copy the first row of energy map to dynamic programming table
          std::copy(m_energyMap[0].begin(), m_energyMap[0].end() - (m_texture->GetWidth() - m_width), dp[0].begin());
  
          // Calculate the dynamic programming table
          for (int y = 1; y < m_height; y++) {
              for (int x = 0; x < m_width; x++) {
                  float left = (x == 0) ? INT_MAX : dp[y - 1][x - 1];
                  float middle = dp[y - 1][x];
                  float right = (x == m_width - 1) ? INT_MAX : dp[y - 1][x + 1];
  
                  dp[y][x] = m_energyMap[y][x] + std::min({ left, middle, right });
              }
          }
  
          // Find the minimum energy path in the last row
          int minEnergyIndex = std::min_element(dp[m_height - 1].begin(), dp[m_height - 1].end()) - dp[m_height - 1].begin();
  
          // Backtrack to find the seam indices
          seamIndices.push_back(minEnergyIndex);
          for (int y = m_height - 2; y >= 0; y--) {
              float currEnergy = dp[y][minEnergyIndex];
  
              int leftIndex = (minEnergyIndex > 0) ? minEnergyIndex - 1 : minEnergyIndex;
              int rightIndex = (minEnergyIndex < m_width - 1) ? minEnergyIndex + 1 : minEnergyIndex;
  
              float leftEnergy = dp[y][leftIndex];
              float rightEnergy = dp[y][rightIndex];
  
              if (leftEnergy < currEnergy) {
                  minEnergyIndex = leftIndex;
              }
              else if (rightEnergy < currEnergy) {
                  minEnergyIndex = rightIndex;
              }
  
              seamIndices.push_back(minEnergyIndex);
          }
  
          std::reverse(seamIndices.begin(), seamIndices.end());
          return seamIndices;
      }
  ```

  

Seam 去除：

  用於剛剛拿到的Seam移除圖片中對應位置的像素（能量消耗最低的路徑）。

  ```
  void SeamCarving::RemoveSeamFromImage(const std::vector<int>& seam)
      {
          std::vector<std::vector<unsigned char>> buffer(m_height, std::vector<unsigned char>(4 * (m_width - 1)));
  
          for (int y = 0; y < m_height; y++) {
              int seamIndex = seam[y];
              std::memcpy(buffer[y].data(), m_buffer + (y * m_width + 0) * 4, seamIndex * 4);
              std::memcpy(buffer[y].data() + seamIndex * 4, m_buffer + (y * m_width + seamIndex + 1) * 4, (m_width - seamIndex - 1) * 4);
          }
          
          m_width--;
  
          for (int y = 0; y < m_height; y++) {
              std::memcpy(m_buffer + (y * m_width) * 4, buffer[y].data(), m_width * 4);
          }
      }
  ```



成果:

![2Dworld/edge_detection_x.png at master · z22756392z/2Dworld · GitHub](https://github.com/z22756392z/2Dworld/blob/master/Image/edge_detection_x.png?raw=True)

![2Dworld/edge_detection_y.png at master · z22756392z/2Dworld · GitHub](https://github.com/z22756392z/2Dworld/blob/master/Image/edge_detection_y.png?raw=True)

![2Dworld/edge_detection_xy.png at master · z22756392z/2Dworld · GitHub](https://github.com/z22756392z/2Dworld/blob/master/Image/edge_detection_xy.png?raw=True)

![2Dworld/energy_map.png at master · z22756392z/2Dworld · GitHub](https://github.com/z22756392z/2Dworld/blob/master/Image/energy_map.png?raw=True)

![2Dworld/seam_carving.png at master · z22756392z/2Dworld · GitHub](https://github.com/z22756392z/2Dworld/blob/master/Image/seam_carving.png?raw=True)

![2Dworld/seam_carved.png at master · z22756392z/2Dworld · GitHub](https://github.com/z22756392z/2Dworld/blob/master/Image/seam_carved.png?raw=True)
