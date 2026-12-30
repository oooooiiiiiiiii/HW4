# 41443124 金廷臻
---
## HW4: Sparse Matrix Class (Doubly-Linked Circular Lists)
---

## 1. 解題說明
<img width="1456" height="1082" alt="image" src="https://github.com/user-attachments/assets/db2a30a4-f671-4a81-b779-7d109e88df08" />
<img width="1370" height="382" alt="image" src="https://github.com/user-attachments/assets/1d9de7fd-1926-4d70-869d-afa77e74cf6a" />
<img width="1350" height="1016" alt="image" src="https://github.com/user-attachments/assets/8c88fcb0-09fb-45b5-a10f-a1fd74666eaf" />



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
#include <iostream>   // 標準輸入輸出串流
#include <ctime>      // 提供 clock 與 CLOCKS_PER_SEC 量測執行時間
#include <cstddef>    // 提供 NULL 定義以維持舊版編譯器相容性
using namespace std;

// 前向宣告 Matrix 樣板類別 讓 MatrixNode 能夠宣告它為 friend
template <class T>
class Matrix;

// 稀疏矩陣節點類別 儲存單一非零元素與列行雙向環狀指標
template <class T>
class MatrixNode {
    friend class Matrix<T>; // 允許 Matrix 直接存取節點私有欄位

private:
    int row;               // 元素所在列索引
    int col;               // 元素所在行索引
    T value;               // 元素數值
    MatrixNode<T>* rowLink;// 指向同一列下一個非零節點或列標頭
    MatrixNode<T>* colLink;// 指向同一行下一個非零節點或行標頭

public:
    // 預設建構子 建立標頭節點並將指標設為 NULL
    MatrixNode() : row(0), col(0), value(T()), rowLink(NULL), colLink(NULL) {}
    // 帶參數建構子 建立一般非零節點並指定列行連結
    MatrixNode(const int& r, const int& c, T v, MatrixNode<T>* R, MatrixNode<T>* C)
        : row(r), col(c), value(v), rowLink(R), colLink(C) {}
};

// 稀疏矩陣類別 以列標頭陣列與行標頭陣列維護十字環狀鏈結串列
template <class T>
class Matrix {
private:
    int rows;                  // 矩陣總列數
    int cols;                  // 矩陣總行數
    MatrixNode<T>** rowHeads;  // 每一列環狀串列的標頭節點指標陣列
    MatrixNode<T>** colHeads;  // 每一行環狀串列的標頭節點指標陣列

    // 釋放所有非零節點 行列標頭節點與標頭陣列 避免記憶體洩漏
    void clear() {
        if (rowHeads != NULL) {
            for (int i = 0; i < rows; ++i) {
                MatrixNode<T>* head = rowHeads[i];
                if (head == NULL) continue;

                // 沿著第 i 列環狀串列逐一刪除資料節點
                MatrixNode<T>* cur = head->rowLink;
                while (cur != head) {
                    MatrixNode<T>* next = cur->rowLink;
                    delete cur;
                    cur = next;
                }
                delete head; // 釋放該列標頭節點
            }
            delete[] rowHeads;
            rowHeads = NULL;
        }

        if (colHeads != NULL) {
            for (int j = 0; j < cols; ++j) {
                delete colHeads[j]; // 釋放各行標頭節點
            }
            delete[] colHeads;
            colHeads = NULL;
        }

        rows = 0;
        cols = 0;
    }

    // 依座標插入新節點 若同座標已存在則累加 抵銷為零時從列環與行環移除
    void insertOrAdd(int r, int c, T val) {
        if (val == T() || r < 0 || r >= rows || c < 0 || c >= cols) return; // 忽略零值與越界座標

        // 在第 r 列找到第一個 col 大於或等於 c 的節點位置
        MatrixNode<T>* rPrev = rowHeads[r];
        MatrixNode<T>* rCur = rPrev->rowLink;
        while (rCur != rowHeads[r] && rCur->col < c) {
            rPrev = rCur;
            rCur = rCur->rowLink;
        }
        // 若同座標已存在 累加數值 歸零則同時自列環與行環卸除
        if (rCur != rowHeads[r] && rCur->col == c) {
            rCur->value += val;
            if (rCur->value == T()) {
                rPrev->rowLink = rCur->rowLink; // 從列環移除
                MatrixNode<T>* cPrev = colHeads[c];
                MatrixNode<T>* cCur = cPrev->colLink;
                while (cCur != colHeads[c] && cCur != rCur) {
                    cPrev = cCur;
                    cCur = cCur->colLink;
                }
                if (cCur == rCur) {
                    cPrev->colLink = rCur->colLink; // 從行環移除
                }
                delete rCur;
            }
            return;
        }

        // 建立新節點並接回第 r 列的環狀串列
        MatrixNode<T>* node = new MatrixNode<T>(r, c, val, rCur, NULL);
        rPrev->rowLink = node;

        // 在第 c 行找到正確插入位置並接回行環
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
    // 預設建構子 建立維度為 0 的空矩陣
    Matrix() : rows(0), cols(0), rowHeads(NULL), colHeads(NULL) {}

    // 指定維度建構子 若維度合法則初始化行列標頭
    Matrix(int r, int c) : rows(0), cols(0), rowHeads(NULL), colHeads(NULL) {
        if (r > 0 && c > 0) initHead(r, c);
    }

    // 初始化行列標頭陣列 讓每個空標頭都形成自環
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

    // 解構子 物件結束時回收所有動態配置節點
    ~Matrix() {
        clear();
    }

    // 複製建構子 深拷貝來源矩陣並同步重建列環與行環
    Matrix(const Matrix<T>& a) : rows(0), cols(0), rowHeads(NULL), colHeads(NULL) {
        if (a.rows <= 0 || a.cols <= 0 || a.rowHeads == NULL || a.colHeads == NULL) return;

        initHead(a.rows, a.cols);
        MatrixNode<T>** colTails = new MatrixNode<T>*[cols]; // 記錄各行尾端 加速行環串接
        for (int j = 0; j < cols; ++j) colTails[j] = colHeads[j];

        for (int i = 0; i < rows; ++i) {
            MatrixNode<T>* srcHead = a.rowHeads[i];
            if (srcHead == NULL) continue;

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
        for (int j = 0; j < cols; ++j) colTails[j]->colLink = colHeads[j]; // 閉合各行環
        delete[] colTails;
    }

    // 指派運算子 排除自我指派後清除舊資料並執行深拷貝
    Matrix<T>& operator=(const Matrix<T>& a) {
        if (this == &a) return *this;

        clear();
        if (a.rows <= 0 || a.cols <= 0 || a.rowHeads == NULL || a.colHeads == NULL) {
            return *this;
        }

        initHead(a.rows, a.cols);
        MatrixNode<T>** colTails = new MatrixNode<T>*[cols];
        for (int j = 0; j < cols; ++j) colTails[j] = colHeads[j];

        for (int i = 0; i < rows; ++i) {
            MatrixNode<T>* srcHead = a.rowHeads[i];
            if (srcHead == NULL) continue;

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

    // 輸出矩陣維度與非零三元組 由類別內部直接存取節點
    void print(ostream& os) const {
       // os << rows << " " << cols << "\n";
        if (rowHeads == NULL) return;

        for (int i = 0; i < rows; ++i) {
            MatrixNode<T>* head = rowHeads[i];
            if (head == NULL) continue;

            MatrixNode<T>* cur = head->rowLink;
            while (cur != head) {
                os << cur->row << " " << cur->col << " " << cur->value << "\n";
                cur = cur->rowLink;
            }
        }
    }

    // 輸入運算子 讀取 rows cols nonZeroCount 與對應三元組並建立結構
    friend istream& operator>>(istream& is, Matrix<T>& m) {
        int r, c, nn;
        if (!(is >> r >> c >> nn)) return is;

        m.initHead(r, c);

        int tr, tc;
        T val;
        for (int k = 0; k < nn; ++k) {
            if (!(is >> tr >> tc >> val)) break;
            if (val == T()) continue;
            if (tr < 0 || tr >= r || tc < 0 || tc >= c) continue;
            m.insertOrAdd(tr, tc, val);
        }
        return is;
    }

    // 輸出運算子 委派給 print 成員函式避免樣板友元權限問題
    friend ostream& operator<<(ostream& os, const Matrix<T>& m) {
        m.print(os);
        return os;
    }

    // 矩陣轉置 沿行環走訪並交換列行座標重建十字環狀串列
    Matrix<T> Transpose() const {
        Matrix<T> res;
        if (rows <= 0 || cols <= 0 || rowHeads == NULL) return res;

        res.initHead(cols, rows);
        MatrixNode<T>** colTails = new MatrixNode<T>*[res.cols];
        for (int j = 0; j < res.cols; ++j) colTails[j] = res.colHeads[j];

        for (int j = 0; j < cols; ++j) {
            MatrixNode<T>* srcHead = colHeads[j];
            if (srcHead == NULL) continue;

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

    // 矩陣加法 逐列以雙指標合併非零元素 總和為零則不建節點
    Matrix<T> operator+(const Matrix<T>& b) const {
        Matrix<T> res;
        if (rows != b.rows || cols != b.cols || rowHeads == NULL || b.rowHeads == NULL) {
            return res; // 維度不合或未初始化時回傳空矩陣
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
            while (curA != headA) { // 補齊 A 剩餘的非零節點
                int c = curA->col;
                MatrixNode<T>* node = new MatrixNode<T>(i, c, curA->value, res.rowHeads[i], res.colHeads[c]);
                rowTail->rowLink = node;
                rowTail = node;
                colTails[c]->colLink = node;
                colTails[c] = node;
                curA = curA->rowLink;
            }
            while (curB != headB) { // 補齊 B 剩餘的非零節點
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

    // 矩陣減法 逐列以雙指標相減 B 獨有元素需變號
    Matrix<T> operator-(const Matrix<T>& b) const {
        Matrix<T> res;
        if (rows != b.rows || cols != b.cols || rowHeads == NULL || b.rowHeads == NULL) {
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
            while (curA != headA) { // 補齊 A 剩餘的非零節點
                int c = curA->col;
                MatrixNode<T>* node = new MatrixNode<T>(i, c, curA->value, res.rowHeads[i], res.colHeads[c]);
                rowTail->rowLink = node;
                rowTail = node;
                colTails[c]->colLink = node;
                colTails[c] = node;
                curA = curA->rowLink;
            }
            while (curB != headB) { // 補齊 B 剩餘的非零節點並變號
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

    // 矩陣乘法 以 A 的第 i 列環狀串列搭配 B 的第 j 行環狀串列計算內積
    Matrix<T> operator*(const Matrix<T>& b) const {
        Matrix<T> res;
        if (cols != b.rows || rowHeads == NULL || b.colHeads == NULL) {
            return res; // 內維度不相符時回傳空矩陣
        }

        res.initHead(rows, b.cols);
        MatrixNode<T>** colTails = new MatrixNode<T>*[res.cols];
        for (int j = 0; j < res.cols; ++j) colTails[j] = res.colHeads[j];

        for (int i = 0; i < rows; ++i) {
            MatrixNode<T>* headA = rowHeads[i];
            if (headA->rowLink == headA) continue; // 略過空列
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

// 主程式 測試矩陣讀入 複製 指派 轉置 加減乘 並使用 clock 記錄各階段耗時
int main(void) {
    clock_t start, finish;
    Matrix<int> A, B;

    cout << "輸入矩陣 A (rows cols nonZeroCount): ";
    start = clock();
    if (!(cin >> A)) return 0;
    finish = clock();
    cout << "cin >> A 需時: " << (double)(finish - start) / CLOCKS_PER_SEC << "s\n";

    start = clock();
    Matrix<int> C = A; // 測試複製建構子
    finish = clock();
    cout << "C Copy A 需時: " << (double)(finish - start) / CLOCKS_PER_SEC << "s\n";

    Matrix<int> D;
    start = clock();
    D = A; // 測試指派運算子
    finish = clock();
    cout << "指派 D 需時: " << (double)(finish - start) / CLOCKS_PER_SEC << "s\n";

    start = clock();
    Matrix<int> AT = A.Transpose(); // 測試轉置
    finish = clock();
    cout << "Transpose(A) 需時: " << (double)(finish - start) / CLOCKS_PER_SEC << "s\n";

    cout << "A:\n" << A;
    cout << "Copy C:\n" << C;
    cout << "Assign D:\n" << D;
    cout << "Transpose(A):\n" << AT;

    cout << "輸入矩陣 B (rows cols nonZeroCount): ";
    if (cin >> B) {
        start = clock();
        Matrix<int> sum = A + B; // 測試加法
        finish = clock();
        cout << "A + B 需時: " << (double)(finish - start) / CLOCKS_PER_SEC << "s\n";

        start = clock();
        Matrix<int> diff = A - B; // 測試減法
        finish = clock();
        cout << "A - B 需時: " << (double)(finish - start) / CLOCKS_PER_SEC << "s\n";

        start = clock();
        Matrix<int> prod = A * B; // 測試乘法
        finish = clock();
        cout << "A * B 需時: " << (double)(finish - start) / CLOCKS_PER_SEC << "s\n";

        cout << "A + B:\n" << sum<<endl;
        cout << "A - B:\n" << diff<<endl;
        cout << "A * B:\n" << prod<<endl;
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
| 測試一 讀入與輸出 | 3 3 與三元組 | 維度與非零項依列行遞增印出 | <img width="878" height="192" alt="image" src="https://github.com/user-attachments/assets/b2edfd6e-33e0-4d87-981a-5b7d3450c73d" /><img width="812" height="188" alt="image" src="https://github.com/user-attachments/assets/e384eafb-30a9-48bb-8db8-0340c5a4da3e" />|
| 測試二 複製與指派 | 以 A 建立 C 與 D | C D 內容與 A 相同且獨立 |<img width="246" height="374" alt="image" src="https://github.com/user-attachments/assets/3cd7801c-cad1-4170-9bff-804662033be6" />|
| 測試三 轉置運算 | 非方陣稀疏矩陣 | 行列互換且非零座標對調 |<img width="262" height="190" alt="image" src="https://github.com/user-attachments/assets/5347935e-1696-4654-9641-11ab59fae26d" />|
| 測試四 加減與相乘 | 兩張可運算矩陣 | 抵銷項不輸出 結果正確 |<img width="170" height="828" alt="image" src="https://github.com/user-attachments/assets/a3265256-05b4-43f0-9024-d3a25b2ae906" />|

### 編譯與執行指令

```bash
g++ -std=c++17 hw4.cpp -o hw4
./hw4
```

<!-- 放圖位置：終端機編譯與執行完整畫面截圖 -->

---
## 6. 效能量測

* **使用平台:** Paiza.IO
* <img width="1034" height="150" alt="image" src="https://github.com/user-attachments/assets/1ed3734e-6943-4210-8ba0-99e3e10d27c8" />
* <img width="964" height="102" alt="image" src="https://github.com/user-attachments/assets/ce23b86b-ea01-4905-be5a-4c3e284c4b15" />


* **消耗空間:18.3KB** 
* **耗費時間:0.000065s** 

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
