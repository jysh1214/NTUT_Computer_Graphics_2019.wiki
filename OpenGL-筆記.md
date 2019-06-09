# OpenGL 筆記

## Creating a window
在畫出畫面之前，需要創建一個 OpenGL Context 和一個用於顯示的窗口。

其中最流行的幾個 Library 有 GLUT, GLFW 等等。在這裡我們使用 GLFW。

## Hello Window

### GLFW Window

首先引入：
```c++
#include <glad/glad.h>
#include <GLFW/glfw3.h>
```

創建 main function, 實體化 GLFW window:
```c++
int main()
{
    glfwInit(); // 初始化 GLFW
    // 使用 glfwWindowHint 來配置 GLFW
    glfwWindowHint(GLFW_CONTEXT_VERSION_MAJOR, 3);
    glfwWindowHint(GLFW_CONTEXT_VERSION_MINOR, 3);
    glfwWindowHint(GLFW_OPENGL_PROFILE, GLFW_OPENGL_CORE_PROFILE);
    // 如果是 Mac OS 需要下面這行
    // glfwWindowHint(GLFW_OPENGL_FORWARD_COMPAT, GL_TRUE);
  
    return 0;
}
```

接下來創建一個 window object:
```c++
// glfwCreateWindow(長, 寬, 窗口名稱, ...)
GLFWwindow* window = glfwCreateWindow(800, 600, "LearnOpenGL", NULL, NULL);
if (window == NULL) // 例外處理
{
    std::cout << "Failed to create GLFW window" << std::endl;
    glfwTerminate();
    return -1;
}
// glfwCreateWindow 會產生一個 window obj, 可以讓其他 GLFW function 使用
glfwMakeContextCurrent(window); // 通知 GLFW 將此 window 設為目前程式的 context
```

### GLAD
GLAD 是用來管理 OpenGL 的 function pointers, 所以在調用 OpenGL function 之前需要初始化 GLAD。
```c++
if (!gladLoadGLLoader((GLADloadproc)glfwGetProcAddress))
{
    std::cout << "Failed to initialize GLAD" << std::endl;
    return -1;
}   
```

### Viewport
在開始渲染之前，我們必須告訴 OpenGL 渲染視窗(rendering window)的大小，即 Viewport，這樣 OpenGL 才能根據 window 大小顯示數據和座標。通過調用 glViewport 函數來設置視窗的維度(Dimension):
```c++
// glViewport(左下角座標x, 左下角座標y, 視窗高度, 視窗寬度)
glViewport(0, 0, 800, 600);
```
也可以將 viewport 的維度設置比 GLFW window 的維度小，之後 OpenGL 的渲染會在這一個更小的 window 顯示，這樣的話也可以將一些元素顯示在 OpenGL 的 Viewport 之外。

然而每次 window 大小被改變時，viewport也應該被調整。我們會使用一個 callback function, 會在每次 window 大小被改變時被調用：
```c++
void framebuffer_size_callback(GLFWwindow* window, int width, int height)
{
    glViewport(0, 0, width, height);
}
```

告訴 GLFW 每當改變 window 大小時，就呼叫這個函數：
```c++
glfwSetFramebufferSizeCallback(window, framebuffer_size_callback);  
```
當 window 第一次顯示時，framebuffer_size_callback也會被調用

### Render Loop
我們可不希望我們的程式繪製一個圖像後就立即關閉，我們希望在我們主動關閉前不斷繪製並能夠接受使用者輸入。因此，我們需要加入一個 while 循環，稱之為 render loop, 它能讓我們在 GLFW 退出前一直運行：
```c++
while (!glfwWindowShouldClose(window))
{
    glfwSwapBuffers(window);
    glfwPollEvents();
}
```

- glfwWindowShouldClose：
檢查 GLFW 是否被要求退出，如果是，回傳 true。

- glfwSwapBuffers：
會調用儲存 GLFW window 每一個像素顏色值的 buffer, 並用來繪製和顯示在螢幕上。

- glfwPollEvents：
檢查有無觸發事件（鍵盤輸入，滑鼠移動等等），更新 window 狀態，並調用對應的callback function。

```
Double Buffer
單一緩衝可能會產生圖像閃爍的問題，這是因為圖像不是一下生成出來的，而是從左到右，由上而下繪製出來。為了規避這些問題，我們使用雙緩衝。前緩衝保存最終圖像，會在螢幕上顯示，後緩衝負責繪製。當所有渲染指令結束後，交換前後緩衝，圖像就立即顯示出來了。
```

### Release
當 render loop 結束時，需要正確釋放之前分配的資源，在 main function 底下調用 glfwTerminate:
```c++
glfwTerminate();
return 0;
```

### Input
我們希望能在 GLFW 中實現一些輸入控制：
```c++
void processInput(GLFWwindow *window)
{
    if (glfwGetKey(window, GLFW_KEY_ESCAPE) == GLFW_PRESS) // 判斷 ESC 是否按下
        glfwSetWindowShouldClose(window, true);
}
```

在 render loop 中加入 input 功能：
```c++
while (!glfwWindowShouldClose(window))
{
    processInput(window);

    glfwSwapBuffers(window);
    glfwPollEvents();
}  
```

### Rendering
將渲染效果放入 render loop 中：
```c++
// render loop
while (!glfwWindowShouldClose(window))
{
    // input
    processInput(window);

    /* rendering commands here */

    //check and call events and swap the buffers
    glfwPollEvents();
    glfwSwapBuffers(window);
}
```

### Clear Color
將螢幕清空為指定的顏色：
```c++
glClearColor(0.2f, 0.3f, 0.3f, 1.0f);
glClear(GL_COLOR_BUFFER_BIT);
```

## Shaders
```
本教材將 Shader章節 與 Hello Triangle章節 互換！先講解著色器再講解實做。
```
通俗解釋：什麼是Shader？

- 什麼是Shader？Shader可以翻譯為著色器，分為Vertex Shader & Pixel Shader ，即：頂點著色器和像素著色器。Shader主要指的是可編程管線的算法片段。
- 什麼是管線？因為圖形渲染象流水線一樣的順序執行，所以形象說法，下文所涉及的處理流水線就是這種東西。

需要注意的：關於老顯卡和新顯卡的區別是什麼？

- 以前老顯卡是不能編程的，所以叫固定管線。
- 詳細說明：以前固定管線時代，頂點的運算是固定不變的，就是坐標變換，比如投影到屏幕上的坐標換算，後來GPU出現了，頂點的運算就可以編程了，把這些操作頂點的算法叫shader。

通俗解釋：什麼是Vertex Shader？

- 什麼是Vertex？稱頂點，由於模型是由很多坐標點定義的，這些點就是Vertex。
- 什麼是Vertex Shader？用來改變物體模型外形，由於模型是由點構成的，因此改變點就是改變外形。

通俗解釋：什麼是Pixel Shader？

- 什麼是Pixel？稱像素，即一個像素點，像素點可以變化不同的顏色，由眾多的像素點就可以組成我們現在所見的電腦顯示內容。
- 什麼是Pixel Shader？當模型頂點變換完之後，需要填充顏色，這些填充算法是針對屏幕上的每個像素，所以叫Pixel Shader（像素著色器），以前這些內容是不能通過編程控制的，後來顯示卡的GPU出來後就可以編程控制了，因此這些算法叫piexl shader。
- 常見的毛髮效果渲染：遊戲引擎裡面，動物身上所渲染的一根根毛髮，就是用了Pixel Shader，因為毛髮這種是針對每個像素的，所以要用到Pixel shader。

### Fixed Function Graphics Pipeline
固定功能的圖形處理流水線（fixed function graphics pipeline）能夠實現Vertex Shader和Pixel Shader的顯卡的圖形處理流水線被稱作為是可編程的，相對而言，在此之前的圖形處理流水線被稱作為是固定功能（fixed function）。

### Vertex Shader & ~~Pixel~~ Fragment Shader
雖然實現Vertex Shader和Pixel Shader功能的圖形流水線被稱作為是可編程的，但是實際上可編程的只有流水線的一部分，正如Vertex Shader 和Pixel Shader的字面意思一樣，現在可編程的部分只有處理頂點的和處理像素的單元。

Vertex Shader 和 Pixel Shader（Direct3D）在不同的文檔裡面有不同的叫法，Nvidia在自己的OpenGL擴展中把Vertex Shader叫做Vertex Program、把Pixel Shader叫做Texture Shader，3D labs在自己提出一份OpenGL 2.0的提議裡面把這兩者分別叫做`Vertex Shader`和`Fragment Shader`。拋開叫法的差異，實際上的功能都是差不多的。本教材即使用`Vertex Shader`和`Fragment Shader`。

OpenGL本身是個狀態機，可藉由呼叫函式來控制各種狀態：
![](https://github.com/jysh1214/NTUT_Computer_Graphics_2019/blob/master/img/opengl_machine.png)

### GLSL
著色器是一種叫`GLSL`的類c語言寫成的。它包含一些針對向量與矩陣的操作。

一個典型的著色器有著下面結構：
```c++
#version version_number
in type in_variable_name;
in type in_variable_name;

out type out_variable_name;

uniform type uniform_name;

int main()
{
  // 處理輸入並進行一些圖形操作
  ...
  // 輸出處理過的結果到輸出變量
  out_variable_name = weird_stuff_we_processed;
}
```

當我們討論到頂點著色器時，每個輸入的變量也叫頂點屬性(Vertex Attribute)。

我們能聲明的頂點屬性是有上限的，可以查詢`GL_MAX_VERTEX_ATTRIBS`來獲取上限：
```c++
int nrAttributes;
glGetIntegerv(GL_MAX_VERTEX_ATTRIBS, &nrAttributes);
std::cout << "Maximum nr of vertex attributes supported: " << nrAttributes << std::endl;
```
至少都會有16個，大部分情況下夠用了。

### Types
和其他語言一樣，`GLSL`有數據類型可以指定變量的種類：`int`, `float`, `double`, `unit`, `bool`。
`GLSL`也有兩種容器，分別是向量(Vector)，和矩陣(Matrix)。

- 向量(Vector)：

| 類型       | 意義 |
| --------  | -------------------------- |
| vecN      | 包含N個float分量的向量        |
| bvecN     | 包含N個bool分量的向量         |
| ivecN     | 包含N個int分量的向量          |
| uvecN     | 包含N個unsigned int分量的向量 |
| dvecN     | 包含N個double分量的向量       |

向量也允許重組(Swizzling):
```c++
vec2 someVec;
vec4 differentVec = someVec.xyxx;
vec3 anotherVec = differentVec.zyw;
vec4 otherVec = someVec.xxxx + anotherVec.yxzy;
```
也可以組合：
```c++
vec2 vect = vec2(0.5, 0.7);
vec4 result = vec4(vect, 0.0, 0.0);
vec4 otherResult = vec4(result.xyz, 1.0);
```

### Inputs and Outputs
雖然著色器都是各自獨立的小程式，但都是著色器程序的一部份，所以著色器要有輸入輸出才能交流。
`GLSL`定義了`in`和`out`關鍵字來實現。只要一個著色器的輸出和下一個著色器的輸入匹配，就會傳遞下去，但在頂點著色器和片段著色器中有一些不同。

```
著色器程序為所有著色器連結起來的程序，之後在 Hello Triangle章節有詳細說明。
```

- 頂點著色器：
為了定義頂點數據如何管理，我們使用`location`指定輸入的數據，以增加運作效率。
頂點著色器需要為它的輸入提供一個額外的`layout`標示，這樣才能把它連結到頂點數據。
範例：
```c++
layout (location = 0)
```

- 片段著色器：
片段著色器需要一個`vec4`顏色輸出變量，因為片段著色器需要生成一個最終輸出的顏色，如果沒有定義顏色，OpenGL 會把你的物體渲染成黑色或白色。

所以我們打算從一個著色器向另一個著色器發送數據時，在發送端宣告一個輸出，在接收端宣告一個輸入，當兩方類型和名子都一樣時，OpenGL 就會把兩個變量連結在一起（在連結程序對象時完成），就能發送數據了。以下為範例：

頂點著色器：
```c++
#version 330 core // 版本聲明 330 對應 OpenGL 3.3
layout (location = 0) in vec3 aPos; // 位置變量的屬性位置值為0

out vec4 vertexColor; // 為片段著色器指定一個顏色輸出

void main()
{
    gl_Position = vec4(aPos, 1.0); // 將 vec3 改為 vec4
    vertexColor = vec4(0.5, 0.0, 0.0, 1.0); // 輸出顏色為暗紅色
}
```

片段著色器:
```c++
#version 330 core // 版本聲明 330 對應 OpenGL 3.3
out vec4 FragColor;

in vec4 vertexColor; // 頂點著色器傳來的變量

void main()
{
    FragColor = vertexColor;
}
```
### Uniform
uniform 是一種從 CPU 向 GPU 中著色器發送數據的方式，但 uniform 與頂點屬性有些不同：
- uniform 是全域的(Global)，可以在任意階段拜訪
- uniform 會一直保有它們的值，直到被更改

片段著色器：
```c++
#version 330 core
out vec4 FragColor;

uniform vec4 ourColor; // 在 OpenGL 程式碼中宣告這個變量

void main()
{
    FragColor = ourColor;
}
```
因為 uniform 是全域的，所以可以在任何著色器中定義它，而無須通過頂點著色器傳遞給片段著色器。

```
如果你宣告了一個 uniform，卻沒有在 GLSL中使用它，可能會發生錯誤！
```

現在這個 uniform 值現在還是空的，沒有指定為任何數據。想要指定數值給它，就必須要透過著色器中 uniform 屬性的索引/位置值。當我們得到uniform 屬性的索引/位置值後，我們就可以更新他的值了。這次我們不給它單獨一個顏色，而是隨著時間改變：
```c++
float timeValue = glfwGetTime();
float greenValue = (sin(timeValue) / 2.0f) + 0.5f;
int vertexColorLocation = glGetUniformLocation(shaderProgram, "ourColor");
glUseProgram(shaderProgram);
glUniform4f(vertexColorLocation, 0.0f, greenValue, 0.0f, 1.0f);
```
首先我們通過`glfwGetTime()`獲取現在秒數`x`，然後使用`(sin(x)/2 + 0.5)`讓值介於(0.0, 1.0)，最後將結果存到`greenValue`裡面。

接著，我們使用`glGetUniformLocation`來查詢`uniform ourColor`的位置值，如果`glGetUniformLocation`返回`-1`就代表沒找到。最後，可以通過`glUniform4f`更新`uniform ourColor`的值。

注意，查詢`uniform`不要求你使用著色器程序，但更新一個`uniform`之前必須要調用`glUseProgram`，因為它是在激活程序中設置`uniform`的。

因為 OpenGL 的核心是c，所以不支持多型，在函數參數不同時就要定義新函數， glUniform函數就是例子：

| 後綴    | 意義 |
| ------ | -------------------------- |
| f      | 函數需要一個float作為它的參數         |
| i      | 函數需要一個int作為它的參數           |
| ui     | 函數需要一個unsigned int作為它的參數  |
| 3f     | 函數需要三個float作為它的參數         |
| fv     | 函數需要一個float向量作為它的參數      |

現在可以利用`uniform`來渲染了，在每一次 render loop 中，更新它的值：
```c++
while(!glfwWindowShouldClose(window))
{
    // 輸入
    processInput(window);

    // 渲染
    // 清除顏色緩衝
    glClearColor(0.2f, 0.3f, 0.3f, 1.0f);
    glClear(GL_COLOR_BUFFER_BIT);

    // 激活著色程序
    glUseProgram(shaderProgram);

    // 更新 uniform 顏色
    float timeValue = glfwGetTime();
    float greenValue = sin(timeValue) / 2.0f + 0.5f;
    int vertexColorLocation = glGetUniformLocation(shaderProgram, "ourColor");
    glUniform4f(vertexColorLocation, 0.0f, greenValue, 0.0f, 1.0f);

    // 繪製三角形
    glBindVertexArray(VAO);
    glDrawArrays(GL_TRIANGLES, 0, 3);

    // 交換緩衝並檢查IO事件
    glfwSwapBuffers(window);
    glfwPollEvents();
}
```

## Hello Triangle
```
名詞解釋：
- 頂點數組對象： Vertex Array Object, VAO
- 頂點緩衝對象： Vertex Buffer Object, VBO
- 索引緩衝對象： Element Buffer Object, EBO or Index Buffer Object, IBO
```
在 OpenGL 中，所有事物都在3D空間中，但螢幕和window卻是2D像素組，因此 OpenGL大部分的工作都是把3D座標轉換成2D座標。這個處理過程是由 OpenGL 的 Graphics Pipeline(原始圖形數據經過運輸管道，期間經過各種變化處理最終顯示在螢幕上)管理的。

圖形渲染可以分成兩個部份：
- 把3D座標轉換成2D座標
- 把2D座標轉變成實際有顏色的像素

在這裡，我們會簡單討論一下 graphics pipeline，以及它的應用方式。
```c++
2D座標與像素也是不同的，2D像素是2D座標的近似值，2D像素受到你螢幕的分辨率限制。
```

graphics pipeline 接受一組3D座標，然後把他們轉變為螢幕上有色2D像素。他們可以並行處理，因此可以在 GPU 上每個處理核心並行運作，從而快速處理你的數據。這些在 GPU 上運作的程序就稱為 Shader。而 OpenGL Shader 是用 OpenGL Shader Language(GLSL) 寫成的。

首先，我們以數組的形式傳遞三個3D座標作為 graphics pipeline 的輸入，用來表示一個三角形，這組數據叫做頂點數據(Vertex Data)，是一系列頂點的集合。一個頂點(Vertex)。而頂點數據是用頂點屬性(Vertex Attribute)表示的。
```
為了讓 OpenGL 知道我們的座標和顏色值， OpenGL 需要你去指定這些數據所表示的渲染類型。這些提示叫做圖元(Primitive)，以下有幾個例子：
- GL_POINTS：渲染成點
- GL_TRIANGLES：渲染成三角形
- GL_LINE_STRIP：渲染成線
...
```
graphics pipeline 分為幾個步驟：
```
頂點著色器(Vertex Shader) -> 圖元裝配(Primitive Assembly) -> 幾何著色器(Geometry Shader) -> 光柵化階段(Rasterization Stage) -> 片段著色器(Fragment Shader) -> Alpha測試和混合(Alpha Test and Blending)
```

- 頂點著色器(Vertex Shader): 
graphics pipeline 的第一個部份是頂點著色器(Vertex Shader)，它把一個單獨的頂點作為輸入。頂點著色器住要目的是把3D座標轉換成另一種3D座標（後面會解釋），同時頂點著色器允許我們對頂點屬性做一些基本處理。

- 圖元裝配(Primitive Assembly):
圖元裝配將頂點著色器輸出的頂點作為輸入(如果是GL_POINTS, 那就是一個頂點)，並把所有點裝配成指定圖元的形狀，本章節的範例是三角形。

- 幾何著色器(Geometry Shader):
圖元裝配的輸出會傳遞給幾何著色器。幾何著色器把圖元形式的一系列頂點的集合作為輸入，他可以通過產生新頂點構造出新的圖元來生成其他形狀，本章節的範例是三角形。

- 光柵化階段(Rasterization Stage):
幾何著色器的輸出會被傳入光柵化階段，這裡它會把圖元映射為最終螢幕上的相應像素，生成片段(Fragment)以供片段著色器(Fragment Shader)使用。在片段著色器執行之前會執行裁切(Clipping)，會丟棄超過你視野以外的像素，以提昇執行效率。

```
OpenGL 中的 fragment 是 OpenGL 渲染一個像素所需的所有數據。
```

- 片段著色器(Fragment Shader):
片段著色器的主要目的為了計算一個像素的最終顏色，這也是所有 OpenGL 高級效果所產生的地方。片段著色器包含所有3D場景的數據（比如光照，陰影，光的顏色等等）。

- Alpha測試和混合階段(Alpha Test and Blending):
在所有對應顏色值確定後，會被傳到Alpha測試和混合階段。這個階段會檢測 fragment 的深度，判斷這個像素是在其他物體的前後，也會檢查alpha值，並對物體進行混合(Blend)。

### Vertex Input
開始繪圖之前，我們必須先給 OpenGL 輸入一些頂點數據。OpenGL 是一個3D圖形庫，所以輸入進去的座標都是3D座標(x, y, z)。OpenGL不是簡單地把所有3D座標都轉換成2D像素，OpenGL 僅當3D座標在(x, y, z)上都介於(-1.0, 1.0)時才會顯示它。在所謂標準化設備座標(Normalized Device Coordinates, NDC)範圍內的座標才會顯示在螢幕上，範圍外的座標都不會顯示。

由於我們希望渲染一個三角形，要指定三個頂點：
```c++
float vertices[] = { // 都在(-1.0, 1.0)範圍
    -0.5f, -0.5f, 0.0f,
     0.5f, -0.5f, 0.0f,
     0.0f,  0.5f, 0.0f
}; 
```
這裡的z軸座標可理解為深度，如果離太遠，就會被丟棄，以節省資源。

```
標準化設備座標(Normalized Device Coordinates, NDC)
一旦你的頂點座標已經在頂點著色器處理過，它們就是標準化設備座標了。落在範圍外的座標都會被丟棄，不會顯示在螢幕上。
你的標準化設備座標接著會通過 glViewport 函數，進行視角轉換(Viewport Transform)，轉變為螢幕空間座標(Screen-space Coordinates)，得到的螢幕空間座標又會被轉換成 fragment 輸入到片段著色器中。 
```

定義這些數據後，我們會這些數據發送到GPU上，並透過 VBO 來管理，它會在GPU RAM中儲存大量頂點。當數據發送到 GPU RAM 後，頂點著色器就能很快處理。
每一個 VBO 都有獨一無二的ID，我們使用`glGenBuffers`函數生成：
```c++
unsigned int VBO;
glGenBuffers(1, &VBO); // glGenBuffers(VBO ID, VBO obj)
```

OpenGL 有很多緩衝對象類型，而頂點緩衝對象的類型是`GL_ARRAY_BUFFER`。使用`glBindBuffer`函數綁定：
```c++
glBindBuffer(GL_ARRAY_BUFFER, VBO);  
```

之後可以調用`glBufferData`函數，會把之前定義的頂點數據複製到 buffer 中：
```c++
// glBufferData 是一個專門用來把使用者定義數據複製到當前綁定的 buffer 的函數。
glBufferData(GL_ARRAY_BUFFER, sizeof(vertices), vertices, GL_STATIC_DRAW);
```
`glBufferData`:
- 第一個參數：目標緩衝的類型
- 第二個參數：傳輸數據的大小
- 第三個參數：實際數據
- 第四個參數：GPU管理數據方式

`glBufferData`第四個參數指定了我們希望GPU如何管理我們的數據，有三種形式：
```
- GL_STATIC_DRAW：
數據不會或幾乎不會改變。

- GL_DYNAMIC_DRAW：
數據會被改變很多。

- GL_STREAM_DRAW：
數據每次被繪製時都會被改變。
```

本章節中所用的三角形範例位置數據不會改變，所以`GL_STATIC_DRAW`最適合。
現在我已經把這些數據儲存到 GPU RAM 之中，並用 VBO 管理。之後我們會創立一個頂點著色器和片段著色器來處理這些數據。

### Vertex Shader
如果我們打算做渲染的話，現代 OpenGL 要求我們至少設置一個頂點著色器和片段著色器，我們會配置兩個簡單的著色器來繪製我們的三角形：
```
- 頂點著色器(Vertex Shader)
- 片段著色器(Fragment Shader)
```

第一件事情是使用著色器語言`GLSL`(OpenGL Shading Language)編寫頂點著色器，然後編譯它。

編寫`GLSL`頂點著色器：
```c++
#version 330 core
layout (location = 0) in vec3 aPos;

void main()
{
    gl_Position = vec4(aPos.x, aPos.y, aPos.z, 1.0);
}
```

使用`in`關鍵字，輸入頂點屬性(Input Vertex Attribute)。
GLSL 有一個向量數據類型，包含的分量數目可以從後錯綴看出(vec3 有3個分量， vec4 有4個分量等等)。

```
向量(Vector)
在 GLSL 中一個向量最多有4個分量，可以通過 vec.x, vec.y, vec.z 和 vec.w 來獲取。注意 vec.w 不是表達空間中的位置，而是用在透視除法(Perspective Division)上。
```

為了設置頂點著色器的輸出，我們必須把位置數據給預定的 `gl_Position`，它在幕後是`vec4`類型的。在`main`函數的最後，`gl_Position`設置的值會成為該頂點著色器的輸出。由於我們輸入的是一個`vec3`的分量，必須轉成`vec4`，同時將`w`分量設成`1.0`。

### Compiling a Shader
我們已經編寫了一個頂點著色器（儲存在c的字串中），為了能讓 OpenGL 使用它，我們必須動態編譯它的代碼。

首先要創建一個著色器物件，注意一樣是用ID來引用，所以儲存著色器為`unsigned int`，使用`glCreateShader`:
```c++
unsigned int vertexShader;
vertexShader = glCreateShader(GL_VERTEX_SHADER);
```

我們需要把創建的著色器類型以參數形式提供給`glCreateShader`。因為我們創建一個頂點著色器，所以傳遞的參數是`GL_VERTEX_SHADER`。

下一步，將著色器代碼附加在著色器物件上，然後編譯它：
```c++
// glShaderSource(要編譯的著色器物件, 字串數量, 著色器代碼源, ...)
glShaderSource(vertexShader, 1, &vertexShaderSource, NULL);
glCompileShader(vertexShader);
```

想要檢查編譯是否成功的話：
```c++
int  success;
char infoLog[512];
glGetShaderiv(vertexShader, GL_COMPILE_STATUS, &success);

if(!success)
{
    glGetShaderInfoLog(vertexShader, 512, NULL, infoLog);
    // 列印出錯誤訊息
    std::cout << "ERROR::SHADER::VERTEX::COMPILATION_FAILED\n" << infoLog << std::endl;
}
```
如果編譯的時候沒有任何錯誤，就編譯成功了。

### Fragment Shader
片段著色器是第二個也是最後一個我們打算用來渲染三角形的著色器。片段著色器所做的是計算像素最後的顏色輸出。

在計算機圖學中，顏色被表示成4個元素的數組：RGBA(紅，綠，藍，透明度)，每個方量強度都在(0.0, 1.0)之間。


```c++
#version 330 core
out vec4 FragColor;

void main()
{
    FragColor = vec4(1.0f, 0.5f, 0.2f, 1.0f);
} 
```
使用`out`輸出變量。可以看出變量`FragColor`為不透明的橘色。

編譯片段著色器跟編譯頂點著色器類似，只是著色器類型為`GL_FRAGMENT_SHADER`：
```c++
unsigned int fragmentShader;
fragmentShader = glCreateShader(GL_FRAGMENT_SHADER);
glShaderSource(fragmentShader, 1, &fragmentShaderSource, NULL);
glCompileShader(fragmentShader);
```

現在兩個著色器都編譯了，剩下的事情就是把兩個著色器連接到一個用來渲染的著色器程序(Shader Program)中。

### Shader Program
著色器程序物件(Shader Program Object)是多個著色器合併之後最終連結完成的版本。在這之前編譯完成的著色器必須把它們連結(Link)成一個著色器程序物件，在渲染物件的時候激活這個著色器程序，將會被調用去渲染物件。

每個著色器輸出連接到下一個著色器輸入，當輸入與輸出不匹配時，會得到錯誤訊息。

創建一個著色器程序物件：
```c++
unsigned int shaderProgram;
shaderProgram = glCreateProgram();
```

把之前編譯的著色器附加到程序上，然後用`glLinkProgram`連接：
```c++
glAttachShader(shaderProgram, vertexShader);
glAttachShader(shaderProgram, fragmentShader);
glLinkProgram(shaderProgram);
```

想要檢查連接著色器是否成功的話：
```c++
glGetProgramiv(shaderProgram, GL_LINK_STATUS, &success);
if(!success) {
    glGetProgramInfoLog(shaderProgram, 512, NULL, infoLog);
    ...
}
```

調用`glUseProgram`函數，激活剛剛創建的著色器程序物件：
```c++
glUseProgram(shaderProgram);
```

在使用`glUseProgram`函數之後，每個著色器和渲染都會調用這個程序，因此我們之前創建的著色器物件已經不需要了，記得刪除：
```c++
glDeleteShader(vertexShader);
glDeleteShader(fragmentShader);
```

我們已經將頂點數據發送給 GPU 了，並指示如何處理它。但 GPU 並不知道如何將頂點數據對應到頂點著色器的頂點屬性(vertex attribute)上。我們須告訴 OpenGL 如何獲取頂點數據的屬性。

### Linking Vertex Attributes
我們必須在渲染前告訴 OpenGL 如何解釋頂點數據：
![](https://github.com/jysh1214/NTUT_Computer_Graphics_2019/blob/master/img/vertex_buffer_formatted.png)
- 位置數據被儲存為32位元浮點數
- 每個位置包含三個值
- 三個值之間緊密排列(tightly packed)
- 數據中第一個值會在 buffer 開始的位置

有了這些訊息我們可以使用`glVertexAttribPointer`函數告訴 OpenGL 該如何解析頂點數據：
```c++
glVertexAttribPointer(0, 3, GL_FLOAT, GL_FALSE, 3 * sizeof(float), (void*)0);
glEnableVertexAttribArray(0);
```
`glVertexAttribPointer`:
- 第一參數：
指定我們要配置的頂點屬性。(詳情請見Shader章節)

- 第二參數：
頂點屬性大小，這裡是`vec3`。

- 第三參數：
指定數據類型，這裡是`GL_FLOAT`。

- 第四參數：
是否希望標準化(Normalize)。如果為`GL_TRUE`則被映射到(0.0, 1.0)之間。

- 第五參數：
第五參數為步長(Stride)，它告訴我們連續頂點之間的間隔。

- 第六參數：
最後一個參數類型是`void*`，所以我們需要強制類型轉換。它表示緩衝起始點的位移量(offset)。由於這裡從頭開始，所以是0。

```
每個頂點屬性從一個 VBO 管理的內存中獲得它的數據，而程序中有多個 VBO，具體是哪個 VBO 獲取則是在通過調用 glVertexAttribPointer 時綁定到 GL_ARRAY_BUFFER 的 VBO 決定的。
```

現在我已經定義了 OpenGL 該如何解釋頂點數據，我們現在應該使用`glEnableVertexAttribArray`，以頂點數據位置為參數，啟用頂點屬性。我們使用一個 VBO 將頂點數據初始化到緩衝中，並建立頂點著色器和片段著色器。現在可以在 OpenGL 中繪製一個物體了：
```c++
// 0. 複製頂點數據到緩衝中給 OpenGL 用
glBindBuffer(GL_ARRAY_BUFFER, VBO);
glBufferData(GL_ARRAY_BUFFER, sizeof(vertices), vertices, GL_STATIC_DRAW);
// 1. 設置頂點屬性 pointers
glVertexAttribPointer(0, 3, GL_FLOAT, GL_FALSE, 3 * sizeof(float), (void*)0);
glEnableVertexAttribArray(0);
// 2. 使用著色器程序去渲染物體
glUseProgram(shaderProgram);
// 3. 繪製物體
someOpenGLFunctionThatDrawsOurTriangle();
```

每次繪圖都要重複這樣的動作，綁定正確的緩衝對象，為每個物體配置所有頂點屬性變成一件麻煩事。

## Textures

## Transformations

## Coordinate Systems

## Reference
[1][Learn OpenGL](https://learnopengl.com/)

[2][Learn OpenGL CN](https://learnopengl-cn.github.io/)

[3][逍遙文工作室-著色器 (Shader)](https://cg2010studio.com/2011/06/29/shader/)