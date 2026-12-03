# Project 12 - Operating System

本資料夾收錄 Nand2Tetris Project 12 的 Jack OS 實作與各類別測試程式。目標是以 Jack 語言實作 Hack 平台的 8 個作業系統類別：`Math`、`String`、`Array`、`Output`、`Screen`、`Keyboard`、`Memory`、`Sys`。

## 目錄結構

```text
12/
├── README.md
├── Array.jack / Keyboard.jack / Math.jack / Memory.jack
├── Output.jack / Screen.jack / String.jack / Sys.jack
├── ArrayTest/
├── KeyboardTest/
├── MathTest/
├── MemoryTest/          # 含 MemoryDiag/ 診斷測試
├── OutputTest/
├── ScreenTest/
├── StringTest/
└── SysTest/
```

- 根目錄 `.jack`：本次 Project 12 的 OS 類別實作。
- `*Test/`：各類別的測試程式。部分目錄包含該測試用的 `.jack/.vm` 副本、`.tst/.cmp/.out` 或示意輸出圖檔。

## OS 類別摘要

| 類別 | 主要 API / 職責 | 實作重點 |
| --- | --- | --- |
| `Math` | `init`, `abs`, `multiply`, `divide`, `sqrt`, `min`, `max` | 以 `twoToThe` 位元表實作乘法；`divide` 處理正負號並以遞迴 `dividePos` 計算；`sqrt` 由高位到低位試探。 |
| `String` | `new`, `dispose`, `length`, `charAt`, `setCharAt`, `appendChar`, `eraseLastChar`, `intValue`, `setInt`, `newLine`, `backSpace`, `doubleQuote` | 內部維護 `str/len/maxLen`；`intValue` 支援負號與非數字提前停止；`setInt` 以遞迴輸出數字。 |
| `Array` | `new`, `dispose` | `new` 檢查大小後呼叫 `Memory.alloc`；`dispose` 呼叫 `Memory.deAlloc`。 |
| `Output` | `init`, `moveCursor`, `printChar`, `printString`, `printInt`, `println`, `backSpace` | 建立 11x8 字元點陣表；`printChar` 直接寫入螢幕記憶體，處理換行(128)/退格(129)與游標捲動。 |
| `Screen` | `init`, `clearScreen`, `setColor`, `drawPixel`, `drawLine`, `drawRectangle`, `drawCircle` | 預先建立 `twoToThe`、`rowOffset`、`div16` 查表，加速像素定址；水平線可整字(word)寫入。 |
| `Keyboard` | `init`, `keyPressed`, `readChar`, `readLine`, `readInt` | 直接讀取 RAM[24576]；`readChar` 顯示游標方塊、等待按鍵放開並回顯；`readLine` 使用固定緩衝。 |
| `Memory` | `init`, `peek`, `poke`, `alloc`, `deAlloc` | Heap 從 2048 開始；`alloc` 使用 first-fit，足夠大時分割區塊；`deAlloc` 將區塊插回 free list；heap overflow 回傳 `Sys.error(6)`。 |
| `Sys` | `init`, `halt`, `wait`, `error` | `init` 依序初始化 OS 類別後呼叫 `Main.main()`，結束進入 `halt`；`error` 印出 `ERR<code>` 後停機。 |

## 各類別函式個別作用

### Array

| 函式 | 作用 |
| --- | --- |
| `new(size)` | 檢查 `size > 0`（否則 `Sys.error(2)`），向 `Memory.alloc` 取得記憶體，回傳陣列基底。 |
| `dispose()` | 將陣列交還 `Memory.deAlloc` 回收。 |

### Keyboard

| 函式 | 作用 |
| --- | --- |
| `init()` | 預留的初始化入口，目前無需設定。 |
| `keyPressed()` | 讀取鍵盤記憶體 `RAM[24576]`，回傳目前按下的字元（未按為 0）。 |
| `readChar()` | 顯示游標方塊、等待按鍵按下並放開，回顯字元（換行/退格除外），回傳該字元。 |
| `readLine(message)` | 先印出提示字串，逐字讀入（支援退格刪除與換行結束），回傳最多 64 字元的字串。 |
| `readInt(message)` | 以 `readLine` 取得字串後呼叫 `intValue` 轉成整數並釋放字串。 |

### Math

| 函式 | 作用 |
| --- | --- |
| `init()` | 建立 `twoToThe` 位元表（2 的 0～15 次方），供其他函式取位元使用。 |
| `bit(x, i)` | 回傳 `x` 第 `i` 位是否為 1。 |
| `abs(x)` | 回傳絕對值。 |
| `multiply(x, y)` | 以逐位測試 `y` 並累加移位後的 `x` 實作乘法。 |
| `divide(x, y)` | 處理正負號後呼叫 `dividePos`；`y = 0` 時 `Sys.error(3)`。 |
| `dividePos(x, y)` | 以遞迴與 `2*q*y` 比較計算非負除法商。 |
| `sqrt(x)` | 由高位位元往下試探，找出不大於 `x` 的最大平方根；負數 `Sys.error(4)`。 |
| `max(a, b)` | 回傳兩數較大者。 |
| `min(a, b)` | 回傳兩數較小者。 |

### Memory

| 函式 | 作用 |
| --- | --- |
| `init()` | 將 heap 設在 2048，初始化 free list 的第一個區塊（length 14334）。 |
| `peek(address)` | 直接讀取 `RAM[address]`。 |
| `poke(address, value)` | 直接寫入 `RAM[address]`。 |
| `alloc(size)` | first-fit 搜尋 free list，區塊夠大時分割，回傳可用區塊基底；找不到則 `Sys.error(6)`。 |
| `deAlloc(o)` | 將物件區塊插回 free list 前端（未與相鄰區塊合併）。 |

### Output

| 函式 | 作用 |
| --- | --- |
| `initMap()` | 建立 `charMaps` 並逐一 `create` 各字元的 11×8 點陣（0～126）。 |
| `create(index, ...)` | 為指定字元建立大小 11 的點陣陣列並存入 `charMaps`。 |
| `getMap(c)` | 回傳字元點陣；超出 32～126 的字元改用 0（黑色方塊）。 |
| `moveCursor(i, j)` | 將文字游標移到第 `i` 列第 `j` 行（範圍檢查，錯誤 `Sys.error(20)`）。 |
| `printChar(c)` | 在游標處寫入字元點陣（依欄位奇偶合併高低位元組），處理換行(128)與退格(129)，並推進游標。 |
| `printString(s)` | 逐字元呼叫 `printChar` 印出整個字串。 |
| `printInt(i)` | 建立暫存字串、以 `setInt` 轉換後印出並釋放。 |
| `println()` | 將游標移至下一列開頭，到底時回到第 0 列。 |
| `backSpace()` | 游標退一格（必要時換到上一列末），並以空白清除該字元。 |

### Screen

| 函式 | 作用 |
| --- | --- |
| `init()` | 建立 `twoToThe` 位元遮罩、`rowOffset`（y×32）與 `div16`（x÷16）查表，設定螢幕基底 16384。 |
| `clearScreen()` | 將 8192 個螢幕 word 全部寫 0 清空畫面。 |
| `setColor(b)` | 設定後續繪圖為白（true）或黑（false）。 |
| `drawPixel(x, y)` | 由查表算出位址與位元遮罩，read-modify-write 單一像素；座標越界 `Sys.error(7)`。 |
| `drawLine(x1, y1, x2, y2)` | 以 Bresenham 方式畫線，水平/垂直線走特例；越界 `Sys.error(8)`。 |
| `drawHorizontalLine(x1, x2, y)` | 整段水平線，對齊 16 位元時以 word 一次寫入加速。 |
| `drawRectangle(x1, y1, x2, y2)` | 逐列呼叫 `drawHorizontalLine` 填滿矩形；參數不合法 `Sys.error(9)`。 |
| `drawCircle(x, y, r)` | 以 `dx = sqrt(r² - dy²)` 逐列畫水平線逼近圓形；越界 `Sys.error(12)`、半徑不合法 `Sys.error(13)`。 |

### String

| 函式 | 作用 |
| --- | --- |
| `new(maxLength)` | 建立字串物件，必要時配置底層 `Array`；負長度 `Sys.error(14)`。 |
| `dispose()` | 釋放底層陣列與字串物件本身。 |
| `length()` | 回傳目前字串長度。 |
| `charAt(j)` | 回傳第 `j` 個字元；索引越界 `Sys.error(15)`。 |
| `setCharAt(j, c)` | 設定第 `j` 個字元；索引越界 `Sys.error(16)`。 |
| `appendChar(c)` | 在字尾附加字元並回傳自身；已滿 `Sys.error(17)`。 |
| `eraseLastChar()` | 刪除最後一個字元；空字串 `Sys.error(18)`。 |
| `intValue()` | 解析字串為整數，支援負號，遇非數字提前停止。 |
| `setInt(val)` | 清空後將整數（含負號）轉成字串寫入。 |
| `setIntHelper(val)` | 以遞迴逐位取末位數字轉字元，供 `setInt` 使用。 |
| `newLine()` | 回傳換行字元碼 128。 |
| `backSpace()` | 回傳退格字元碼 129。 |
| `doubleQuote()` | 回傳雙引號字元碼 34。 |

### Sys

| 函式 | 作用 |
| --- | --- |
| `init()` | 依序 `Memory`、`Math`、`Screen`、`Output`、`Keyboard` 初始化，呼叫 `Main.main()` 後停機。 |
| `halt()` | 進入無窮迴圈，停止程式執行。 |
| `wait(duration)` | 執行約 `duration` 次延遲迴圈，並在鍵盤出現中斷鍵（130/132）時提前返回；負值 `Sys.error(1)`。 |
| `error(errorCode)` | 印出 `ERR<code>` 後呼叫 `halt()` 停機。 |

## 測試程式

| 測試 | 類型 | 驗證方式 / 預期結果 |
| --- | --- | --- |
| `ArrayTest` | 自動 | `ArrayTest.tst` 比對 RAM[8000..8003] = `222, 122, 100, 10`；目前 `ArrayTest.out` 與 `.cmp` 一致。 |
| `MathTest` | 自動 | `MathTest.tst` 比對 RAM[8000..8013]；目前 `MathTest.out` 與 `.cmp` 一致。 |
| `MemoryTest` | 自動 | `MemoryTest.tst` 比對 RAM[8000..8005] = `333, 334, 222, 122, 100, 10`；目前 `MemoryTest.out` 與 `.cmp` 一致。 |
| `MemoryTest/MemoryDiag` | 診斷 | 依 README 逐步檢查 RAM[17000..17008]，用於診斷 alloc/deAlloc 問題。 |
| `KeyboardTest` | 互動/視覺 | 依畫面提示測試 `keyPressed`、`readChar`、`readLine`、`readInt`。 |
| `OutputTest` | 視覺 | 檢查游標、字元、字串、整數、退格與換行輸出；參考 `OutputTestOutput.gif`。 |
| `ScreenTest` | 視覺 | 繪製線、矩形、圓形等圖形；參考 `ScreenTestOutput.gif`。 |
| `StringTest` | 視覺 | 檢查字串建構、append/setCharAt/erase/intValue/setInt 等；參考 `StringTestOutput.gif`。 |
| `SysTest` | 互動 | 按鍵後呼叫 `Sys.wait`，人工確認約 2 秒延遲與錯誤輸出行為。 |

## 執行 / 測試方式

Nand2Tetris Project 12 的標準流程是在 VMEmulator 中載入「被測 OS 類別 + 對應測試程式」。測試目錄中已有部分 `.vm`，但若要驗證目前修改過的 `.jack`，必須先重新編譯再測試。

### 詳細步驟

#### 1. 準備編譯環境

1. 在 `_co/12` 目錄開啟 PowerShell。
2. 確認 Node.js 可用，因為編譯器是本專案自製的 `../JackCompiler11/JackCompiler.js`：

   ```powershell
   node --version
   ```

3. 確認編譯器存在：

   ```powershell
   Test-Path ../JackCompiler11/JackCompiler.js
   ```

#### 2. 選擇要測試的類別並重新編譯

類別與測試目錄的對應如下：

| 要測的類別 | 測試資料夾 | 類型 |
| --- | --- | --- |
| `Array` | `ArrayTest/` | 自動 |
| `Math` | `MathTest/` | 自動 |
| `Memory` | `MemoryTest/` | 自動 |
| `Keyboard` | `KeyboardTest/` | 互動 |
| `Output` | `OutputTest/` | 視覺 |
| `Screen` | `ScreenTest/` | 視覺 |
| `String` | `StringTest/` | 視覺 |
| `Sys` | `SysTest/` | 互動 |

以 `Math` 為例，先把根目錄的實作覆蓋到測試資料夾，再由 JackCompiler 編譯整個測試資料夾：

```powershell
Copy-Item .\Math.jack .\MathTest\Math.jack -Force
node ../JackCompiler11/JackCompiler.js MathTest
```

其他自動測試比照辦理：

```powershell
Copy-Item .\Array.jack .\ArrayTest\Array.jack -Force
node ../JackCompiler11/JackCompiler.js ArrayTest

Copy-Item .\Memory.jack .\MemoryTest\Memory.jack -Force
node ../JackCompiler11/JackCompiler.js MemoryTest
```

也可以一次處理目前可編譯的類別（`Output.jack` 因缺少 class 標頭先排除）：

```powershell
foreach ($c in 'Array','Keyboard','Math','Memory','Screen','String','Sys') {
    Copy-Item ".\$c.jack" ".\${c}Test\$c.jack" -Force
    node ../JackCompiler11/JackCompiler.js "${c}Test"
}
```

編譯成功後，測試資料夾內會產生或更新對應的 `.vm` 檔。

#### 3. 執行自動化測試

1. 啟動 Nand2Tetris 的 VMEmulator。
2. 選擇 `File > Load Directory`，載入 `ArrayTest`、`MathTest` 或 `MemoryTest`。
3. 載入腳本：`ArrayTest.tst`、`MathTest.tst` 或 `MemoryTest.tst`。
4. 三個腳本的流程相同：`load` → 指定 `output-file` 與 `compare-to` → 列出要觀察的 RAM → 重複 1,000,000 次 `vmstep` → `output`。
5. 測試通過的條件是「沒有 compare 錯誤」且執行到 script end；同時可檢查產生的 `.out` 是否與 `.cmp` 一致。
6. 目前記錄的預期值：

| 測試 | 預期 RAM |
| --- | --- |
| `ArrayTest` | `RAM[8000..8003] = 222, 122, 100, 10` |
| `MathTest` | `RAM[8000..8013] = 6, -180, -18000, -18000, 0, 3, -3000, 0, 3, 181, 123, 123, 27, 32767` |
| `MemoryTest` | `RAM[8000..8005] = 333, 334, 222, 122, 100, 10` |

> 若 `MemoryTest` 出現 `RAM[8003]=123`、`RAM[8004]=101/110/111` 或 `RAM[8005]=11`，代表不同配置取得了相同指標；可對照 `MemoryTest/README.txt` 判斷是哪一段 free list 更新出錯。

#### 4. 執行視覺與互動測試

1. `KeyboardTest/`：載入目錄並執行 `Main.vm`，依畫面提示先按空白鍵，再按 `3`，輸入 `JACK`，最後輸入 `-32123`；每一步成功會印出 `ok`。
2. `OutputTest/`：載入 `Main.vm`，檢查游標移動、字元與字串列印、`printInt(-12345)`、`backSpace`、`printInt(6789)`，並與 `OutputTestOutput.gif` 比對。此目錄目前沒有 `Output.vm`，需先修復並編譯 `Output.jack`。
3. `ScreenTest/`：執行後應看到底線、房子、窗戶、門把、屋頂與太陽；與 `ScreenTestOutput.gif` 比對。
4. `StringTest/`：檢查空字串、`appendChar`、`setInt`、`length`、`charAt`、`setCharAt`、`eraseLastChar`、`intValue` 與三個常數字元；與 `StringTestOutput.gif` 比對。
5. `SysTest/`：載入後按任意鍵，`Sys.wait(2000)` 應約延遲兩秒，再檢查畫面提示。
6. `MemoryTest/MemoryDiag/`：載入該子目錄並執行 `MemoryDiag.tst`，依其 `README.html` 逐步檢查 `RAM[17000..17008]`；此測試會寫入螢幕記憶體，因此畫面上出現雜點是正常的。

#### 5. 失敗時的排查順序

1. 先確認 `.jack` 的 API 與測試呼叫一致，包含參數順序與回傳型別。
2. 再檢查編譯後的 `.vm` 是否確實由目前 `.jack` 產生，避免測試到舊檔。
3. 對自動測試，直接看 `.out` 與 `.cmp` 第一個不同的 RAM 位置，回推是哪個函式寫入該位址。
4. 對視覺測試，先檢查螢幕基底 `16384`、資料列與行遊標；字元輸出還要檢查奇偶 column 的合併方式。
5. 不要修改 `.cmp` 或 `.out` 來「讓測試通過」；應修正 OS 原始碼、重新編譯、重新執行。
6. 修正後重跑全部自動測試，避免修好 `Memory` 卻破壞 `Array` 或 `String` 的回歸錯誤。

## 實作重點與注意事項

- `Memory.alloc` 採 first-fit，會分割過大的 free block，但 `deAlloc` 僅插回 free list，未做相鄰區塊合併(coalescing)。
- `Screen` 使用查表避免繪圖時重複計算 `y*32`、`x/16`、bit mask，提升 `drawPixel`/`drawHorizontalLine` 效率。
- `Keyboard.readChar` 會在等待輸入時顯示游標，並對 newline/backspace 做特殊處理。
- `Sys.wait` 目前含鍵盤中斷檢查（key code 130/132）與較短的內層延遲迴圈，行為可能與官方標準實作略有差異。
- `Output.jack` 目前檔案從 `initMap()` 開始，缺少 `class Output { ... }` 標頭與 `charMaps/cursorRow/cursorCol` 等 static 欄位宣告；若要直接以 JackCompiler 編譯此檔，需先補齊類別結構。`OutputTest/` 目錄也沒有對應 `Output.vm`。

## 學系心得

### 1. 從語言層看見系統層

Project 11 學的是「Jack 如何變成 VM」，Project 12 則回答「VM 執行時，那些看似內建的東西從哪裡來」。在程式語言課程裡，`1 + (2 * 3)` 只是一段 expression；在這裡卻必須知道 `*` 會被編譯成 `call Math.multiply 2`，而 `Math.multiply` 沒有硬體乘法器可用，只能用 16 次位元測試與 shift-add 完成。這種從語法往下追到位元的過程，讓我第一次把「高階語言的運算子」與「實際被執行的指令」連起來。

### 2. OS 是語言與硬體之間的合約

八個 OS class 的 API 不只是一個函式清單，而是 Jack 編譯器、VM 與硬體之間共同遵守的合約。編譯器把字串常數展開成 `String.new` 與多次 `String.appendChar`，把陣列存取展開成 `Memory.alloc` 與基底位址計算；`Output.printInt` 則同時依賴 `String.setInt`、字元點陣與螢幕記憶體。任何一個 class 的回傳值或副作用不符合約定，上層看起來就像「語言壞掉」，但問題其實在標準函式庫。

### 3. 有限資源下的資料結構

`Memory.jack` 用每個區塊前兩個 word 記錄 next 與 length，把 heap 串成一條 free list。`alloc` 以 first-fit 找空間，並在區塊過大時分割成較小的 free block；`deAlloc` 把區塊插回鏈結串列。這個設計很精簡，但也讓我清楚看到取捨：不合併相鄰空區塊會造成碎片，分割門檻若設錯又會浪費空間。課堂上的 linked list 在這裡不再只是習題，而是直接決定程式能不能繼續配置物件。

### 4. 數學函式是位元操作的編排

`Math` 的幾個函式沒有呼叫現成函式庫：`bit` 用 `twoToThe` 取出特定位元，`multiply` 逐位累加，`divide` 先處理正負號再遞迴求商，`sqrt` 從高位元開始試探。讀懂之後會發現，所謂「數學能力」在有限硬體上其實是「把運算拆成 16 輪可重複動作的能力」。這也解釋了為什麼書上反覆強調 *O(n)*，其中 *n* 是位元數，而不是輸入數值大小。

### 5. 畫面與輸入本質上都是記憶體

`Screen` 與 `Output` 讓我具體理解 memory-mapped I/O。畫一個點不是呼叫繪圖 API，而是算出 `16384 + rowOffset[y] + div16[x]`，再做 read-modify-write；印一個字元則要取出 11 列點陣，依 column 奇偶把 8-bit 資料塞進同一個 word 的左半或右半。鍵盤也只是一格 RAM[24576]。當輸出、輸入都被還原成記憶體讀寫後，硬體課的位址解碼和軟體課的抽象化就在同一行程式裡相遇。

### 6. 驗證是工程的一部分，不是最後一步

`.tst`、`.cmp` 與 `.out` 的關係讓我學到「測試也是規格」：`ArrayTest`、`MathTest`、`MemoryTest` 把預期結果固定成 RAM 值，任何實作都可以被替換，只要行為符合規格就算通過；`ScreenTest`、`StringTest`、`OutputTest` 則用 gif 記錄視覺規格。除錯時，與其猜測哪一行錯，不如看第一個偏離預期的 RAM 或第一個畫錯的字元，再往回追是哪個 OS 函式寫入它。這種由觀測點反推原因的習慣，比反覆改程式碰運氣有效得多。

### 7. 與課程的對應

| 課程 | 在 Project 12 的對應 |
| --- | --- |
| 計算機結構 | RAM 配置、螢幕記憶體映射、鍵盤暫存器、16-bit word 運算 |
| 作業系統 | heap 管理、配置與回收、錯誤碼、等待與停機服務 |
| 資料結構 | free list、first-fit、區塊分割、陣列與字串表示 |
| 演算法 | 移位加法乘法、遞迴除法、二元搜尋式平方根 |
| 程式語言 | 高階運算子如何被展開成 OS 呼叫，抽象化背後的實作成本 |
| 軟體工程 | 模組介面、回歸測試、以 `.cmp` 作為契約、避免改測試迎合程式 |

### 8. 目前實作的不足與改進方向

這個版本仍有幾處值得改進：`Memory.deAlloc` 未做相鄰區塊合併，可能產生碎片；`Output.jack` 缺少 class 標頭與 static 欄位宣告，無法直接編譯；`Sys.wait` 的內層迴圈與鍵盤中斷行為和教材版本不同。這些問題提醒我，寫完功能不等於完成系統：介面完整性、資源回收策略與既有工具的相容性，都必須一起檢查。整體而言，Project 12 把前面幾個專案累積的硬體、VM 與編譯器串成一條完整路徑，也讓我更能理解學系裡「由上而下設計、由下而上驗證」這句話的意思。

## 參考

- Nand2Tetris Project 12: https://www.nand2tetris.org/project12
- *The Elements of Computing Systems*, Nisan & Schocken, MIT Press
