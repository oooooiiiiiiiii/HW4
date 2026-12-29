# 41443124 金廷臻
---
## HW4: Sparse Matrix Class (Doubly-Linked Circular Lists)
---

## 1. 解題說明

<!-- 放圖位置：題目說明或十字鏈結結構示意圖 -->

**這次作業要實作稀疏矩陣 Sparse Matrix 類別**
**底層改用雙陣列搭配環狀鏈結串列 也就是十字鏈結結構 來儲存所有非零元素**
**除了輸入輸出運算子 複製建構子 指派運算子 解構子之外 還要完成矩陣轉置與加減乘運算 並在主程式使用 clock 測量各個運算的執行時間**

---

### 1-1. 雙陣列與環狀標頭節點

**每個列有各自的標頭節點 rowHeads 每個行也有各自的標頭節點 colHeads**
* **當該列或該行沒有非零元素時 標頭節點的 rowLink 或 colLink 就指回自己**
* **走訪時從標頭節點的下一個節點開始 繞回標頭節點就代表該列或該行走完**
* **新增節點時必須同時串入對應的列環與行環 才能兼顧列向與行向的走訪效率**

---

### 1-2. 類別分工與介面

**這份程式把架構拆成兩個類別來分工合作**
1. **`MatrixNode<T>`** 儲存 row col value 以及 rowLink colLink 指標
2. **`Matrix<T>`** 管理 rows cols rowHeads colHeads 並實作 initHead clear insertOrAdd print 建構解構子與各項運算

---

## 2. 解題策略

**1. 先用 initHead 建立 rowHeads 與 colHeads 環狀標頭 再用 clear 統一釋放節點與陣列 避免重複寫回收邏輯**

**2. 輸入運算子先讀維度 再逐筆讀三元組 透過 insertOrAdd 忽略零值與越界座標 若座標重複就累加 抵銷為零就從雙環移除並釋放節點**

**3. 複製建構子與指派運算子做深拷貝 搭配尾端指標 colTails 加速串接 避免共用指標造成重複釋放**

**4. 輸出運算子呼叫 print 依列印出維度與非零三元組 避開樣板友元存取權限問題**

**5. 加法與減法依列做雙指標合併 乘法用 A 的列環搭配 B 的行環做內積 轉置則沿行環走訪並重建雙環**

**6. 主程式使用 clock 記錄各運算前後的時鐘週期 並除以 CLOCKS_PER_SEC 換算成秒數**

---

## 3. Algorithm Design & Programming

<!-- 放圖位置：類別關聯圖或指標串接流程圖 -->

### 完整程式碼

```cpp
#include<iostream>
#include<ctime>
using namespace std;

// 前向宣告 Matrix 類別 讓 MatrixNode 可以將它設成 friend
template <class T>
class Matrix;

// 節點類別 儲存單一非零元素的座標 數值 以及列與行方向的指標
template <class T>
class MatrixNode {
    friend class Matrix<T>;

private:
    int row;
    int col;
    T value;
    MatrixNode<T>* rowLink;
    MatrixNode<T>* colLink;

public:
    // 預設建構子 用來建立標頭節點
    MatrixNode() : row(0), col(0), value(T()), rowLink(nullptr), colLink(nullptr) {}
    // 帶參數建構子 用來建立一般非零節點
    MatrixNode(const int& r, const int& c, T v, MatrixNode<T>* R, MatrixNode<T>* C)
        : row(r), col(c), value(v), rowLink(R), colLink(C) {}
};

// 稀疏矩陣類別 使用列標頭陣列與行標頭陣列組成十字環狀串列
template <class T>
class Matrix {
private:
    int rows;
    int cols;
    MatrixNode<T>** rowHeads;
    MatrixNode<T>** colHeads;

    // 釋放所有資料節點與行列標頭陣列 避免記憶體洩漏
    void clear() {
        if (rowHeads != nullptr) {
            for (int i = 0; i < rows; ++i) {
                MatrixNode<T>* head = rowHeads[i];
                if (head == nullptr) continue;

                // 沿著列環逐一刪除資料節點
                MatrixNode<T>* cur = head->rowLink;
                while (cur != head) {
                    MatrixNode<T>* next = cur->rowLink;
                    delete cur;
                    cur = next;
                }
                delete head;
            }
            delete[] rowHeads;
            rowHeads = nullptr;
        }

        if (colHeads != nullptr) {
            for (int j = 0; j < cols; ++j) {
                delete colHeads[j];
            }
            delete[] colHeads;
            colHeads = nullptr;
        }

        rows = 0;
        cols = 0;
    }

    // 依座標順序插入節點 若同座標已存在則累加 抵銷成零就從列環與行環移除
    void insertOrAdd(int r, int c, T val) {
        if (val == T() || r < 0 || r >= rows || c < 0 || c >= cols) return;

        // 在第 r 列找到第一個 col 大於或等於 c 的位置
        MatrixNode<T>* rPrev = rowHeads[r];
        MatrixNode<T>* rCur = rPrev->rowLink;
        while (rCur != rowHeads[r] && rCur->col < c) {
            rPrev = rCur;
            rCur = rCur->rowLink;
        }
        // 同座標已存在時累加數值
        if (rCur != rowHeads[r] && rCur->col == c) {
            rCur->value += val;
            if (rCur->value == T()) {
                // 數值歸零 先從列環斷開
                rPrev->rowLink = rCur->rowLink;
                // 再從行環找到該節點並斷開
                MatrixNode<T>* cPrev = colHeads[c];
                MatrixNode<T>* cCur = cPrev->colLink;
                while (cCur != colHeads[c] && cCur != rCur) {
                    cPrev = cCur;
                    cCur = cCur->colLink;
                }
                if (cCur == rCur) {
                    cPrev->colLink = rCur->colLink;
                }
                delete rCur;
            }
            return;
        }

        // 建立新節點並接入列環
        MatrixNode<T>* node = new MatrixNode<T>(r, c, val, rCur, nullptr);
        rPrev->rowLink = node;

        // 在第 c 行找到第一個 row 大於 r 的位置並接入行環
        MatrixNode<T>* cPrev = colHeads[c];
        MatrixNode<T>* cCur = cPrev->colLink;
        while (cCur != colHeads[c] && cCur->row < r) {
            cPrev = cCur;
            cCur = cCur->colLink;
        }
        node->colLink = cCur;
        cPrev->colLink = node;
    }

public:
    // 預設建構子 建立空矩陣
    Matrix() : rows(0), cols(0), rowHeads(nullptr), colHeads(nullptr) {}

    // 指定維度的建構子
    Matrix(int r, int c) : rows(0), cols(0), rowHeads(nullptr), colHeads(nullptr) {
        if (r > 0 && c > 0) initHead(r, c);
    }

    // 配置並初始化行列標頭環 讓每個空標頭都指回自己
    void initHead(int r, int c) {
        clear();
        rows = r;
        cols = c;
        rowHeads = new MatrixNode<T>*[rows];
        colHeads = new MatrixNode<T>*[cols];

        for (int i = 0; i < rows; ++i) {
            rowHeads[i] = new MatrixNode<T>();
            rowHeads[i]->rowLink = rowHeads[i];
        }
        for (int j = 0; j < cols; ++j) {
            colHeads[j] = new MatrixNode<T>();
            colHeads[j]->colLink = colHeads[j];
        }
    }

    // 解構子 釋放所有動態配置記憶體
    ~Matrix() {
        clear();
    }

    // 複製建構子 使用深拷貝建立獨立的新矩陣
    Matrix(const Matrix<T>& a) : rows(0), cols(0), rowHeads(nullptr), colHeads(nullptr) {
        if (a.rows <= 0 || a.cols <= 0 || a.rowHeads == nullptr || a.colHeads == nullptr) return;

        initHead(a.rows, a.cols);
        // 記錄每一行目前的尾端節點 加快行環串接速度
        MatrixNode<T>** colTails = new MatrixNode<T>*[cols];
        for (int j = 0; j < cols; ++j) colTails[j] = colHeads[j];

        for (int i = 0; i < rows; ++i) {
            MatrixNode<T>* srcHead = a.rowHeads[i];
            if (srcHead == nullptr) continue;

            MatrixNode<T>* rowTail = rowHeads[i];
            MatrixNode<T>* cur = srcHead->rowLink;
            while (cur != srcHead) {
                MatrixNode<T>* node = new MatrixNode<T>(
                    cur->row, cur->col, cur->value, rowHeads[i], colHeads[cur->col]
                );
                rowTail->rowLink = node;
                rowTail = node;

                colTails[cur->col]->colLink = node;
                colTails[cur->col] = node;
                cur = cur->rowLink;
            }
        }
        // 將每一行尾端指回標頭 完成環狀結構
        for (int j = 0; j < cols; ++j) colTails[j]->colLink = colHeads[j];
        delete[] colTails;
    }

    // 指派運算子 處理自我指派後再清空舊資料並深拷貝
    Matrix<T>& operator=(const Matrix<T>& a) {
        if (this == &a) return *this;

        clear();
        if (a.rows <= 0 || a.cols <= 0 || a.rowHeads == nullptr || a.colHeads == nullptr) {
            return *this;
        }

        initHead(a.rows, a.cols);
        MatrixNode<T>** colTails = new MatrixNode<T>*[cols];
        for (int j = 0; j < cols; ++j) colTails[j] = colHeads[j];

        for (int i = 0; i < rows; ++i) {
            MatrixNode<T>* srcHead = a.rowHeads[i];
            if (srcHead == nullptr) continue;

            MatrixNode<T>* rowTail = rowHeads[i];
            MatrixNode<T>* cur = srcHead->rowLink;
            while (cur != srcHead) {
                MatrixNode<T>* node = new MatrixNode<T>(
                    cur->row, cur->col, cur->value, rowHeads[i], colHeads[cur->col]
                );
                rowTail->rowLink = node;
                rowTail = node;

                colTails[cur->col]->colLink = node;
                colTails[cur->col] = node;
                cur = cur->rowLink;
            }
        }
        for (int j = 0; j < cols; ++j) colTails[j]->colLink = colHeads[j];
        delete[] colTails;
        return *this;
    }

    // 輸出矩陣維度與所有非零三元組 由類別內部存取節點避免權限問題
    void print(ostream& os) const {
        os << rows << " " << cols << "\n";
        if (rowHeads == nullptr) return;

        for (int i = 0; i < rows; ++i) {
            MatrixNode<T>* head = rowHeads[i];
            if (head == nullptr) continue;

            MatrixNode<T>* cur = head->rowLink;
            while (cur != head) {
                os << cur->row << " " << cur->col << " " << cur->value << "\n";
                cur = cur->rowLink;
            }
        }
    }

    // 輸入運算子 先讀維度再逐筆讀入三元組
    friend istream& operator>>(istream& is, Matrix<T>& m) {
        int r, c;
        if (!(is >> r >> c)) return is;

        m.initHead(r, c);

        int tr, tc;
        T val;
        while (is >> tr >> tc >> val) {
            if (val == T()) continue;
            if (tr < 0 || tr >= r || tc < 0 || tc >= c) continue;
            m.insertOrAdd(tr, tc, val);
        }
        return is;
    }

    // 輸出運算子 透過 print 成員函式印出矩陣
    friend ostream& operator<<(ostream& os, const Matrix<T>& m) {
        m.print(os);
        return os;
    }

    // 矩陣轉置 沿原本的行環走訪並交換列與行座標重建雙環
    Matrix<T> Transpose() const {
        Matrix<T> res;
        if (rows <= 0 || cols <= 0 || rowHeads == nullptr) return res;

        res.initHead(cols, rows);
        MatrixNode<T>** colTails = new MatrixNode<T>*[res.cols];
        for (int j = 0; j < res.cols; ++j) colTails[j] = res.colHeads[j];

        for (int j = 0; j < cols; ++j) {
            MatrixNode<T>* srcHead = colHeads[j];
            if (srcHead == nullptr) continue;

            MatrixNode<T>* rowTail = res.rowHeads[j];
            MatrixNode<T>* cur = srcHead->colLink;
            while (cur != srcHead) {
                int nr = cur->col;
                int nc = cur->row;
                MatrixNode<T>* node = new MatrixNode<T>(
                    nr, nc, cur->value, res.rowHeads[nr], res.colHeads[nc]
                );
                rowTail->rowLink = node;
                rowTail = node;

                colTails[nc]->colLink = node;
                colTails[nc] = node;
                cur = cur->colLink;
            }
        }
        for (int j = 0; j < res.cols; ++j) colTails[j]->colLink = res.colHeads[j];
        delete[] colTails;
        return res;
    }

    // 矩陣加法 逐列用雙指標合併非零元素 相加為零就不建立節點
    Matrix<T> operator+(const Matrix<T>& b) const {
        Matrix<T> res;
        if (rows != b.rows || cols != b.cols || rowHeads == nullptr || b.rowHeads == nullptr) {
            return res;
        }

        res.initHead(rows, cols);
        MatrixNode<T>** colTails = new MatrixNode<T>*[cols];
        for (int j = 0; j < cols; ++j) colTails[j] = res.colHeads[j];

        for (int i = 0; i < rows; ++i) {
            MatrixNode<T>* headA = rowHeads[i];
            MatrixNode<T>* headB = b.rowHeads[i];
            MatrixNode<T>* curA = headA->rowLink;
            MatrixNode<T>* curB = headB->rowLink;
            MatrixNode<T>* rowTail = res.rowHeads[i];

            while (curA != headA && curB != headB) {
                int r = i, c = 0;
                T sum = T();
                if (curA->col < curB->col) {
                    c = curA->col;
                    sum = curA->value;
                    curA = curA->rowLink;
                } else if (curB->col < curA->col) {
                    c = curB->col;
                    sum = curB->value;
                    curB = curB->rowLink;
                } else {
                    c = curA->col;
                    sum = curA->value + curB->value;
                    curA = curA->rowLink;
                    curB = curB->rowLink;
                }
                if (sum != T()) {
                    MatrixNode<T>* node = new MatrixNode<T>(r, c, sum, res.rowHeads[r], res.colHeads[c]);
                    rowTail->rowLink = node;
                    rowTail = node;
                    colTails[c]->colLink = node;
                    colTails[c] = node;
                }
            }
            // 把 A 剩餘的非零節點接上
            while (curA != headA) {
                int c = curA->col;
                MatrixNode<T>* node = new MatrixNode<T>(i, c, curA->value, res.rowHeads[i], res.colHeads[c]);
                rowTail->rowLink = node;
                rowTail = node;
                colTails[c]->colLink = node;
                colTails[c] = node;
                curA = curA->rowLink;
            }
            // 把 B 剩餘的非零節點接上
            while (curB != headB) {
                int c = curB->col;
                MatrixNode<T>* node = new MatrixNode<T>(i, c, curB->value, res.rowHeads[i], res.colHeads[c]);
                rowTail->rowLink = node;
                rowTail = node;
                colTails[c]->colLink = node;
                colTails[c] = node;
                curB = curB->rowLink;
            }
        }

        for (int j = 0; j < cols; ++j) colTails[j]->colLink = res.colHeads[j];
        delete[] colTails;
        return res;
    }

    // 矩陣減法 逐列用雙指標合併 B 獨有的項目要變號
    Matrix<T> operator-(const Matrix<T>& b) const {
        Matrix<T> res;
        if (rows != b.rows || cols != b.cols || rowHeads == nullptr || b.rowHeads == nullptr) {
            return res;
        }

        res.initHead(rows, cols);
        MatrixNode<T>** colTails = new MatrixNode<T>*[cols];
        for (int j = 0; j < cols; ++j) colTails[j] = res.colHeads[j];

        for (int i = 0; i < rows; ++i) {
            MatrixNode<T>* headA = rowHeads[i];
            MatrixNode<T>* headB = b.rowHeads[i];
            MatrixNode<T>* curA = headA->rowLink;
            MatrixNode<T>* curB = headB->rowLink;
            MatrixNode<T>* rowTail = res.rowHeads[i];

            while (curA != headA && curB != headB) {
                int c = 0;
                T diff = T();
                if (curA->col < curB->col) {
                    c = curA->col;
                    diff = curA->value;
                    curA = curA->rowLink;
                } else if (curB->col < curA->col) {
                    c = curB->col;
                    diff = -curB->value;
                    curB = curB->rowLink;
                } else {
                    c = curA->col;
                    diff = curA->value - curB->value;
                    curA = curA->rowLink;
                    curB = curB->rowLink;
                }
                if (diff != T()) {
                    MatrixNode<T>* node = new MatrixNode<T>(i, c, diff, res.rowHeads[i], res.colHeads[c]);
                    rowTail->rowLink = node;
                    rowTail = node;
                    colTails[c]->colLink = node;
                    colTails[c] = node;
                }
            }
            // 把 A 剩餘的非零節點接上
            while (curA != headA) {
                int c = curA->col;
                MatrixNode<T>* node = new MatrixNode<T>(i, c, curA->value, res.rowHeads[i], res.colHeads[c]);
                rowTail->rowLink = node;
                rowTail = node;
                colTails[c]->colLink = node;
                colTails[c] = node;
                curA = curA->rowLink;
            }
            // 把 B 剩餘的非零節點變號後接上
            while (curB != headB) {
                int c = curB->col;
                MatrixNode<T>* node = new MatrixNode<T>(i, c, -curB->value, res.rowHeads[i], res.colHeads[c]);
                rowTail->rowLink = node;
                rowTail = node;
                colTails[c]->colLink = node;
                colTails[c] = node;
                curB = curB->rowLink;
            }
        }

        for (int j = 0; j < cols; ++j) colTails[j]->colLink = res.colHeads[j];
        delete[] colTails;
        return res;
    }

    // 矩陣乘法 用 A 的第 i 列列環與 B 的第 j 行行環做雙指標內積
    Matrix<T> operator*(const Matrix<T>& b) const {
        Matrix<T> res;
        if (cols != b.rows || rowHeads == nullptr || b.colHeads == nullptr) {
            return res;
        }

        res.initHead(rows, b.cols);
        MatrixNode<T>** colTails = new MatrixNode<T>*[res.cols];
        for (int j = 0; j < res.cols; ++j) colTails[j] = res.colHeads[j];

        for (int i = 0; i < rows; ++i) {
            MatrixNode<T>* headA = rowHeads[i];
            if (headA->rowLink == headA) continue;
            MatrixNode<T>* rowTail = res.rowHeads[i];

            for (int j = 0; j < b.cols; ++j) {
                MatrixNode<T>* headB = b.colHeads[j];
                MatrixNode<T>* curA = headA->rowLink;
                MatrixNode<T>* curB = headB->colLink;
                T sum = T();

                while (curA != headA && curB != headB) {
                    if (curA->col < curB->row) {
                        curA = curA->rowLink;
                    } else if (curB->row < curA->col) {
                        curB = curB->colLink;
                    } else {
                        sum += curA->value * curB->value;
                        curA = curA->rowLink;
                        curB = curB->colLink;
                    }
                }

                if (sum != T()) {
                    MatrixNode<T>* node = new MatrixNode<T>(i, j, sum, res.rowHeads[i], res.colHeads[j]);
                    rowTail->rowLink = node;
                    rowTail = node;
                    colTails[j]->colLink = node;
                    colTails[j] = node;
                }
            }
        }

        for (int j = 0; j < res.cols; ++j) colTails[j]->colLink = res.colHeads[j];
        delete[] colTails;
        return res;
    }
};

// 主程式 測試輸入 複製 指派 轉置 加減乘 並用 clock 計算執行時間
int main(void) {
    clock_t start, finish;
    Matrix<int> A, B;

    start = clock();
    if (!(cin >> A)) return 0;
    finish = clock();
    cout << "cin >> A 需時: " << (double)(finish - start) / CLOCKS_PER_SEC << "s\n";
    cin.clear();

    start = clock();
    Matrix<int> C = A;
    finish = clock();
    cout << "Copy C 需時: " << (double)(finish - start) / CLOCKS_PER_SEC << "s\n";

    Matrix<int> D;
    start = clock();
    D = A;
    finish = clock();
    cout << "Assign D 需時: " << (double)(finish - start) / CLOCKS_PER_SEC << "s\n";

    start = clock();
    Matrix<int> AT = A.Transpose();
    finish = clock();
    cout << "Transpose(A) 需時: " << (double)(finish - start) / CLOCKS_PER_SEC << "s\n";

    cout << "A:\n" << A;
    cout << "Copy C:\n" << C;
    cout << "Assign D:\n" << D;
    cout << "Transpose(A):\n" << AT;

    if (cin >> B) {
        start = clock();
        Matrix<int> sum = A + B;
        finish = clock();
        cout << "A + B 需時: " << (double)(finish - start) / CLOCKS_PER_SEC << "s\n";

        start = clock();
        Matrix<int> diff = A - B;
        finish = clock();
        cout << "A - B 需時: " << (double)(finish - start) / CLOCKS_PER_SEC << "s\n";

        start = clock();
        Matrix<int> prod = A * B;
        finish = clock();
        cout << "A * B 需時: " << (double)(finish - start) / CLOCKS_PER_SEC << "s\n";

        cout << "A + B:\n" << sum;
        cout << "A - B:\n" << diff;
        cout << "A * B:\n" << prod;
    }

    return 0;
}
```

---
## 4. 效能分析

**假設矩陣維度為 r x c 非零元素數量分別為 t1 與 t2 結果矩陣非零元素為 k**

| 函式或運算 | 時間複雜度 | 空間複雜度 | 說明 |
| --- | --- | --- | --- |
| initHead | O(r + c) | O(r + c) | 建立行列標頭陣列與環狀起點 |
| 複製建構子與指派運算子 | O(r + c + t) | O(r + c + t) | 深拷貝節點並維護 colTails |
| Transpose | O(r + c + t) | O(r + c + t) | 沿行環走訪並重建轉置雙環 |
| operator+ 與 operator- | O(r + c + t1 + t2) | O(r + c + t1 + t2) | 逐列雙指標合併非零項 |
| operator* | O(r * c_b + t_total) | O(r + c_b + k) | 依列環與行環比對非零項並累計 |

---
## 5. 測試與驗證

### 測試案例

| 測試案例 | 輸入參數 | 預期輸出 | 實際輸出 |
| --- | --- | --- | --- |
| 測試一 讀入與輸出 | 3 3 與三元組 | 維度與非零項依列行遞增印出 | <!-- 放圖位置：測試一執行截圖 --> |
| 測試二 複製與指派 | 以 A 建立 C 與 D | C D 內容與 A 相同且獨立 | <!-- 放圖位置：測試二執行截圖 --> |
| 測試三 轉置運算 | 非方陣稀疏矩陣 | 行列互換且非零座標對調 | <!-- 放圖位置：測試三執行截圖 --> |
| 測試四 加減與相乘 | 兩張可運算矩陣 | 抵銷項不輸出 結果正確 | <!-- 放圖位置：測試四執行截圖 --> |

### 編譯與執行指令

```bash
g++ -std=c++17 hw4.cpp -o hw4
./hw4
```

<!-- 放圖位置：終端機編譯與執行完整畫面截圖 -->

---
## 6. 效能量測

* **使用平台:** <!-- 放圖位置：Paiza.IO 或本機測試環境截圖 -->
* **空間容量:** <!-- 填入記憶體用量 -->
* **耗費時間:** <!-- 填入 clock 測量到的秒數 -->

---
## 7. 申論及開發報告

### 1. 為什麼使用雙陣列環狀串列
**同時維護 rowHeads 與 colHeads 之後 查某一列或某一行的非零項都不用整張矩陣重掃 轉置與乘法也都能直接沿著行環跟列環走訪**

### 2. 記憶體管理與深拷貝
**指標型類別若只做淺拷貝 解構時會重複釋放同一塊記憶體**
**抽成 clear 並在 operator= 先檢查自我指派 可以把回收邏輯集中管理 避免記憶體洩漏**

### 3. 遭遇到的困難與解決方案
* **問題:** 樣板類別中的 `operator<<` 直接存取 `MatrixNode` 的私有成員時會出現無法存取的編譯錯誤 `main` 裡也不能直接讀 `rows`
* **解決方案:** 在 `Matrix` 類別裡新增 `print` 成員函式 由 `operator<<` 呼叫它印出資料 並移除 `main` 裡直接存取私有成員的寫法

---
## 8. 心得

這次寫稀疏矩陣最大的收穫是把雙向環狀指標的串接順序搞清楚<br>
每新增一顆節點都要同時顧好列環與行環 只要少連一條就會在走訪或解構時出事<br>
另外在處理友元函式權限與重複座標累加抵銷時也花了不少時間除錯<br>
跑通之後對 C++ 物件生命週期與記憶體管理真的比以前清楚很多<br>
---
