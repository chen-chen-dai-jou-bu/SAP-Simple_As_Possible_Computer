# Simple-As-Possible Computer (SAP-1) — Verilog Implementation

> 這份專案是「Simple-As-Possible computer（常見稱 SAP-1）」的最小化單匯流排（single-bus）8-bit CPU 實作。  
>  README 說明整體架構、模組職責、控制訊號、指令格式、ROM 內容與如何跑模擬。

---

## 1. 專案特色（依程式碼）

- **8-bit 資料匯流排 `Bus[7:0]`**：所有模組透過 tri-state 匯流排互相傳資料（`Z` 表示放開匯流排）。
- **4-bit 位址**：`PC` 與 `MAR` 都是 4-bit，ROM 以 4-bit 位址讀出 8-bit 指令/資料。
- **IR 指令格式**：`IR` 將 8-bit 指令拆成
  - `opcode = IR[7:4]`（4-bit）
  - `operand = IR[3:0]`（4-bit）
- **指令集（Controller.v）**
  - `0x0`：`LDA`（Load A）
  - `0x1`：`ADD`
  - `0x2`：`SUB`
  - `0xE`：`OUT`
  - `0xF`：`HLT`

---

## 2. 檔案結構

| 檔名 | 角色 |
|---|---|
| `SAP.v` | Top module，把所有元件接成單匯流排 CPU |
| `Controller.v` | 控制器（FSM），輸出 12-bit control word `con` |
| `ROM.v` | 16x8（以 4-bit address）ROM，存放程式/資料 |
| `PC.v` | Program Counter（4-bit），可遞增、可輸出到 Bus 低 4-bit |
| `MAR.v` | Memory Address Register（4-bit），從 Bus 低 4-bit 擷取位址 |
| `IR.v` | Instruction Register（8-bit），輸出 opcode，operand 可上 Bus 低 4-bit |
| `A.v` | A 暫存器（8-bit），可鎖存 Bus，亦可輸出到 Bus、送入 ALU |
| `B.v` | B 暫存器（8-bit），鎖存 Bus 供 ALU 使用 |
| `ALU.v` | 8-bit ALU（支援加/減），結果可輸出到 Bus |
| `Output.v` | Output/LED 暫存器（8-bit），鎖存 Bus 顯示 |
| `*_TestBench.v` | 各模組測試平台（TB） |

---

## 3. Top-level 連接方式（SAP.v）

在 `SAP.v` 中，**所有資料都走 `Bus[7:0]`**，而 `Bus[3:0]` 常被拿來放位址/operand：

- `PC` 以 `EP` 使能輸出到 `Bus[3:0]`
- `MAR` 在 `Lm_`（active-low）時，從 `Bus[3:0]` 鎖存位址
- `ROM` 在 `CE_`（active-low）時，輸出 `ROM_Out` 到 `Bus[7:0]`
- `IR` 在 `Li_`（active-low）時，從 `Bus[7:0]` 鎖存指令；在 `ei_`（active-low enable）時，把 operand 放到 `Bus[3:0]`
- `A` 在 `La_`（active-low）時，從 `Bus[7:0]` 鎖存；在 `ea` 時輸出到 Bus，同時其內部值送入 ALU
- `B` 在 `Lb_`（active-low）時，從 Bus 鎖存供 ALU 使用
- `ALU` 在 `Eu` 時把運算結果丟到 Bus（`Su` 控制加/減）
- `Output` 在 `Lo_`（active-low）時把 Bus 鎖存到 LED/Out

---

## 4. 控制訊號（Controller.v / SAP.v）

`SAP.v` 這行把 `con[11:0]` 拆成 12 個控制訊號：

```verilog
assign {CP, EP, Lm_, CE_, Li_, ei_, La_, ea, Su, Eu, Lb_, Lo_} = con;
```

各訊號含義（依各模組行為）：

- `CP`：PC 計數（PC++）
- `EP`：PC 輸出到 Bus（低 4-bit）
- `Lm_`：MAR 鎖存（active-low）
- `CE_`：ROM 輸出使能（active-low）
- `Li_`：IR 鎖存（active-low）
- `ei_`：IR operand 輸出使能（本專案寫法為 **active-low**：`ei_==0` 才把 operand 放上 Bus[3:0]）
- `La_`：A 鎖存（active-low）
- `ea`：A 輸出到 Bus
- `Su`：ALU 加/減選擇（0:+ / 1:-）
- `Eu`：ALU 輸出到 Bus
- `Lb_`：B 鎖存（active-low）
- `Lo_`：Output 鎖存（active-low）

---

## 5. 指令格式與範例程式（ROM.v）

### 5.1 指令格式
- `IR[7:4]`：opcode
- `IR[3:0]`：operand（通常是記憶體位址）

例如：
- `0x09` = `LDA 0x9`
- `0x1A` = `ADD 0xA`
- `0x2C` = `SUB 0xC`
- `0xE0` = `OUT`（operand 常不使用）
- `0xF0` = `HLT`（operand 常不使用）

### 5.2 ROM 內預設內容（依你目前的 ROM.v）
`ROM.v` 的 case 內看起來意圖是：

- `0x0: 0x09`（LDA 9）
- `0x1: 0x1A`（ADD A）
- `0x2: 0x1B`（ADD B）
- `0x3: 0x2C`（SUB C）
- `0x4: 0xE?`（OUT）
- `0x5: 0xF?`（HLT）
- `0x9: 0x10`、`0xA: 0x14`、`0xB: 0x18`、`0xC: 0x20`（資料區）


---

## 6. 如何編譯/模擬（Icarus Verilog）

### 6.1 安裝工具
- Icarus Verilog（`iverilog`, `vvp`）
- GTKWave（看波形用，可選）

### 6.2 編譯模擬（SAP_TestBench）
在專案目錄下：

```bash
iverilog -g2012 -o sap_tb   SAP.v Controller.v ROM.v PC.v MAR.v IR.v A.v B.v ALU.v Output.v   SAP_TestBench.v

vvp sap_tb
```


### 6.3 建議加入波形輸出（選用）
你可以在 TB 的 `initial` 裡加：

```verilog
$dumpfile("sap.vcd");
$dumpvars(0, SAP_TestBench);
```

然後用：

```bash
gtkwave sap.vcd
```

---

## 7. 除錯/驗證

- **Bus tri-state 衝突**：同一時間只能有一個模組在驅動 Bus（例如 ROM、A、ALU、PC 的輸出）。若同時驅動會出現 `x`/衝突。
- **active-low 訊號**：`Lm_ / Li_ / La_ / Lb_ / Lo_ / CE_` 都是 active-low，寫控制微操作時特別容易搞錯。
- **IR operand enable**：本專案 `IR.v` 用 `ei_ ? 4'bz : Q[3:0]`，表示 `ei_==0` 才把 operand 放上 Bus（active-low enable）。

---

## 8. 延伸

1. **改 ROM 程式/資料**：修改 `ROM.v` 的 `case(address)` 內容即可。
2. **擴充指令集**：在 `Controller.v` 的 `T3`（ps==3）新增 opcode 分支，並增加對應的微操作 state。
3. **修正/強化 ALU**：目前 `ALU.v` 內部把 `{CarryOut, Sum}` 設計成 1+7 位元（共 8-bit），可依需求改成完整 8-bit Sum + Carry。


