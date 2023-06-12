**Seam Carving實作和邊緣偵測皆為[[computational-thinking/seam_carving.jl at 68e5631f5658d779482aa546f8d324ad2b426b27 · mitmath/computational-thinking · GitHub](https://github.com/mitmath/computational-thinking/blob/68e5631f5658d779482aa546f8d324ad2b426b27/lecture_notebooks/seam_carving.jl)](https://github.com/mitmath/computational-thinking/blob/68e5631f5658d779482aa546f8d324ad2b426b27/lecture_notebooks/seam_carving.jl)上的及chatgpt提供的**



## 來源

### 參考

[[(41) Seam Carving | Week 2 | 18.S191 MIT Fall 2020 | Grant Sanderson - YouTube](https://www.youtube.com/watch?v=rpB6zQNsbQU&list=PLZHQObOWTQDMp_VZelDYjka8tnXNpXhzJ&index=2)](https://www.youtube.com/watch?v=rpB6zQNsbQU&list=PLZHQObOWTQDMp_VZelDYjka8tnXNpXhzJ&index=2)

[[computational-thinking/seam_carving.jl at 68e5631f5658d779482aa546f8d324ad2b426b27 · mitmath/computational-thinking · GitHub](https://github.com/mitmath/computational-thinking/blob/68e5631f5658d779482aa546f8d324ad2b426b27/lecture_notebooks/seam_carving.jl)](https://github.com/mitmath/computational-thinking/blob/68e5631f5658d779482aa546f8d324ad2b426b27/lecture_notebooks/seam_carving.jl)

[[seamcarving.pdf (tue.nl)](https://www.win.tue.nl/~wstahw/edu/2IV05/seamcarving.pdf)](https://www.win.tue.nl/~wstahw/edu/2IV05/seamcarving.pdf)

### 套件

[[ocornut/imgui: Dear ImGui: Bloat-free Graphical User interface for C++ with minimal dependencies (github.com)](https://github.com/ocornut/imgui)](https://github.com/ocornut/imgui)

[[g-truc/glm: OpenGL Mathematics (GLM) (github.com)](https://github.com/g-truc/glm)](https://github.com/g-truc/glm)

[[stb/stb_image.h at master · nothings/stb · GitHub](https://github.com/nothings/stb/blob/master/stb_image.h)](https://github.com/nothings/stb/blob/master/stb_image.h)

### 圖片

[[squirrels jpg - Bing images](https://www.bing.com/images/search?view=detailV2&ccid=wJMqH9al&id=70B7301E1A3C030CDE51D051A6A9BA81AC1F98C1&thid=OIP.wJMqH9al-2LgrTM30A89KAHaE7&mediaurl=https%3a%2f%2fth.bing.com%2fth%2fid%2fR.c0932a1fd6a5fb62e0ad3337d00f3d28%3frik%3dwZgfrIG6qaZR0A%26riu%3dhttp%3a%2f%2fi72.servimg.com%2fu%2ff72%2f11%2f02%2f22%2f92%2fdsc_0014.jpg%26ehk%3dyOXWiVGRJoKRsbDKPuiHqRFbWH%2bYn1zfuEhBdWNKJuw%3d%26risl%3d%26pid%3dImgRaw%26r%3d0&exph=532&expw=800&q=squirrels+jpg&simid=608022444522170835&FORM=IRPRST&ck=1D13A65B9DB2D512FA3981201EE889A1&selectedIndex=246&ajaxhist=0&ajaxserp=0)](https://www.bing.com/images/search?view=detailV2&ccid=wJMqH9al&id=70B7301E1A3C030CDE51D051A6A9BA81AC1F98C1&thid=OIP.wJMqH9al-2LgrTM30A89KAHaE7&mediaurl=https%3a%2f%2fth.bing.com%2fth%2fid%2fR.c0932a1fd6a5fb62e0ad3337d00f3d28%3frik%3dwZgfrIG6qaZR0A%26riu%3dhttp%3a%2f%2fi72.servimg.com%2fu%2ff72%2f11%2f02%2f22%2f92%2fdsc_0014.jpg%26ehk%3dyOXWiVGRJoKRsbDKPuiHqRFbWH%2bYn1zfuEhBdWNKJuw%3d%26risl%3d%26pid%3dImgRaw%26r%3d0&exph=532&expw=800&q=squirrels+jpg&simid=608022444522170835&FORM=IRPRST&ck=1D13A65B9DB2D512FA3981201EE889A1&selectedIndex=246&ajaxhist=0&ajaxserp=0)

## Seam Carving 實作

參考自[[computational-thinking/seam_carving.jl at 68e5631f5658d779482aa546f8d324ad2b426b27 · mitmath/computational-thinking · GitHub](https://github.com/mitmath/computational-thinking/blob/68e5631f5658d779482aa546f8d324ad2b426b27/lecture_notebooks/seam_carving.jl)](https://github.com/mitmath/computational-thinking/blob/68e5631f5658d779482aa546f8d324ad2b426b27/lecture_notebooks/seam_carving.jl)

並使用[[glm](https://github.com/g-truc/glm)](https://github.com/g-truc/glm)，[[imgui](https://github.com/ocornut/imgui)](https://github.com/ocornut/imgui)和[[stb_image](https://github.com/nothings/stb/blob/master/stb_image.h)](https://github.com/nothings/stb/blob/master/stb_image.h)在windows作業系統上(使用OpenGL 版本3.3)實作Seam Carving

程式碼:[[2Dworld/SeamCarving.cpp at master · z22756392z/2Dworld · GitHub](https://github.com/z22756392z/2Dworld/blob/master/2Dworld/test/SeamCarving.cpp)](https://github.com/z22756392z/2Dworld/blob/master/2Dworld/test/SeamCarving.cpp)



本專案主要目的為實作Seam Carving 及 理解背後的原理。



成果:

![2Dworld/edge_detection_x.png at master · z22756392z/2Dworld · GitHub](https://github.com/z22756392z/2Dworld/blob/master/Image/edge_detection_x.png?raw=True)

![2Dworld/edge_detection_y.png at master · z22756392z/2Dworld · GitHub](https://github.com/z22756392z/2Dworld/blob/master/Image/edge_detection_y.png?raw=True)

![2Dworld/edge_detection_xy.png at master · z22756392z/2Dworld · GitHub](https://github.com/z22756392z/2Dworld/blob/master/Image/edge_detection_xy.png?raw=True)

![2Dworld/energy_map.png at master · z22756392z/2Dworld · GitHub](https://github.com/z22756392z/2Dworld/blob/master/Image/energy_map.png?raw=True)

![2Dworld/seam_carving.png at master · z22756392z/2Dworld · GitHub](https://github.com/z22756392z/2Dworld/blob/master/Image/seam_carving.png?raw=True)

![2Dworld/seam_carved.png at master · z22756392z/2Dworld · GitHub](https://github.com/z22756392z/2Dworld/blob/master/Image/seam_carved.png?raw=True)