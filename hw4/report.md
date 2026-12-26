# 41443124 金廷臻
---
## Sparse Matrix Class (Doubly-Linked Circular Lists)
---

## 1.解題說明

<!-- 放圖位置：題目說明或十字鏈結結構示意圖 -->

**這次作業要實作稀疏矩陣 Sparse Matrix 類別**
**底層改用雙陣列搭配環狀鏈結串列 也就是十字鏈結結構 來存非零元素**
**除了輸入輸出運算子 複製建構子 指派運算子 解構子之外 還要完成矩陣轉置與加減乘運算**

---

### 1-1.雙陣列與環狀標頭節點

**每個列有各自的標頭節點 rowHeads 每個行也有各自的標頭節點 colHeads**
* **當該列或該行沒有非零元素時 標頭節點的 rowLink 或 colLink 就指回自己**
* **走訪時從標頭節點的下一個開始 繞回標頭節點就代表該列或該行走完**

---

### 1-2.類別分工與介面

**這份程式把整個架構拆成兩個類別來分工合作**
1. **`MatrixNode<T>`** 儲存 row col value 以及 rowLink colLink 指標
2. **`Matrix<T>`** 管理 rows cols rowHeads colHeads 並實作 initHead clear 建構解構子與各項運算

---

## 2.解題策略

**1. 先用 initHead 建立 rowHeads 與 colHeads 環狀標頭 再用 clear 統一釋放節點與陣列 避免重複寫回收邏輯**

**2. 輸入運算子先讀維度 再逐筆讀三元組 忽略零值與越界座標 並同時接進列環與行環**

**3. 複製建構子與指派運算子做深拷貝 搭配尾端指標 colTails 加速串接 避免共用指標造成 double free**

**4. 加法與減法依列做雙指標合併 乘法用 A 的列環搭配 B 的行環做內積 轉置則交換行列並重建雙環**

---

## 3. Algorithm Design & Programming

<!-- 放圖位置：類別關聯圖或指標串接流程圖 -->

### 完整程式碼

```cpp
#include <iostream>
using namespace std;

template <class T>
class Matrix;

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
    MatrixNode() : row(0), col(0), value(T()), rowLink(nullptr), colLink(nullptr) {}
    MatrixNode(const int& r, const int& c, T v, MatrixNode<T>* R, MatrixNode<T>* C)
        : row(r), col(c), value(v), rowLink(R), colLink(C) {}
};

template <class T>
class Matrix {
private:
    int rows;
    int cols;
    MatrixNode<T>** rowHeads;
    MatrixNode<T>** colHeads;

    void clear() {
        if (rowHeads != nullptr) {
            for (int i = 0; i < rows; ++i) {
                MatrixNode<T>* head = rowHeads[i];
                if (head == nullptr) continue;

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

public:
    Matrix() : rows(0), cols(0), rowHeads(nullptr), colHeads(nullptr) {}

    Matrix(int r, int c) : rows(0), cols(0), rowHeads(nullptr), colHeads(nullptr) {
        if (r > 0 && c > 0) initHead(r, c);
    }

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

    ~Matrix() {
        clear();
    }

    Matrix(const Matrix<T>& a) : rows(0), cols(0), rowHeads(nullptr), colHeads(nullptr) {
        if (a.rows <= 0 || a.cols <= 0 || a.rowHeads == nullptr || a.colHeads == nullptr) return;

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
    }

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

    friend istream& operator>>(istream& is, Matrix<T>& m) {
        int r, c;
        if (!(is >> r >> c)) return is;

        m.initHead(r, c);

        int tr, tc;
        T val;
        while (is >> tr >> tc >> val) {
            if (val == T()) continue;
            if (tr < 0 || tr >= r || tc < 0 || tc >= c) continue;

            MatrixNode<T>* node = new MatrixNode<T>(tr, tc, val, nullptr, nullptr);

            MatrixNode<T>* rCur = m.rowHeads[tr];
            while (rCur->rowLink != m.rowHeads[tr]) rCur = rCur->rowLink;
            node->rowLink = m.rowHeads[tr];
            rCur->rowLink = node;

            MatrixNode<T>* cCur = m.colHeads[tc];
            while (cCur->colLink != m.colHeads[tc]) cCur = cCur->colLink;
            node->colLink = m.colHeads[tc];
            cCur->colLink = node;
        }
        return is;
    }

    friend ostream& operator<<(ostream& os, const Matrix<T>& m) {
        os << m.rows << " " << m.cols << "\n";
        if (m.rowHeads == nullptr) return os;

        for (int i = 0; i < m.rows; ++i) {
            MatrixNode<T>* head = m.rowHeads[i];
            if (head == nullptr) continue;

            MatrixNode<T>* cur = head->rowLink;
            while (cur != head) {
                os << cur->row << " " << cur->col << " " << cur->value << "\n";
                cur = cur->rowLink;
            }
        }
        return os;
    }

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
                int c = 0;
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
                    MatrixNode<T>* node = new MatrixNode<T>(i, c, sum, res.rowHeads[i], res.colHeads[c]);
                    rowTail->rowLink = node;
                    rowTail = node;
                    colTails[c]->colLink = node;
                    colTails[c] = node;
                }
            }
            while (curA != headA) {
                int c = curA->col;
                MatrixNode<T>* node = new MatrixNode<T>(i, c, curA->value, res.rowHeads[i], res.colHeads[c]);
                rowTail->rowLink = node;
                rowTail = node;
                colTails[c]->colLink = node;
                colTails[c] = node;
                curA = curA->rowLink;
            }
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
            while (curA != headA) {
                int c = curA->col;
                MatrixNode<T>* node = new MatrixNode<T>(i, c, curA->value, res.rowHeads[i], res.colHeads[c]);
                rowTail->rowLink = node;
                rowTail = node;
                colTails[c]->colLink = node;
                colTails[c] = node;
                curA = curA->rowLink;
            }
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
```

---
## 4.效能分析

**假設矩陣維度為 r x c 非零元素數量分別為 t1 與 t2**

| 函式或運算 | 時間複雜度 | 空間複雜度 | 說明 |
| --- | --- | --- | --- |
| initHead | O(r + c) | O(r + c) | 建立行列標頭陣列與環狀起點 |
| 複製建構子與指派運算子 | O(r + c + t) | O(r + c + t) | 深拷貝節點並維護 colTails |
| Transpose | O(r + c + t) | O(r + c + t) | 沿行環走訪並重建轉置雙環 |
| operator+ 與 operator- | O(r + c + t1 + t2) | O(r + c + t1 + t2) | 逐列雙指標合併非零項 |
| operator* | O(r * c_b + t_total) | O(r + c_b + k) | 依列環與行環比對非零項並累計 |

---
## 5.測試與驗證

### 測試案例:

| 測試案例 | 輸入參數 | 預期輸出 | 實際輸出 |
| --- | --- | --- | --- |
| 測試一 讀入與輸出 | 3 3 與三元組 | 維度與非零項依列行遞增印出 | <!-- 放圖位置：測試一執行截圖 --> |
| 測試二 複製與指派 | 以 A 建立 C 與 D | C D 內容與 A 相同且獨立 | <!-- 放圖位置：測試二執行截圖 --> |
| 測試三 轉置運算 | 非方陣稀疏矩陣 | 行列互換且非零座標對調 | <!-- 放圖位置：測試三執行截圖 --> |
| 測試四 加減與相乘 | 兩張可運算矩陣 | 抵銷項不輸出 結果正確 | <!-- 放圖位置：測試四執行截圖 --> |

### 編譯與執行指令:

```bash
g++ -std=c++17 matrix.cpp -o matrix
./matrix
```

<!-- 放圖位置：終端機編譯與執行完整畫面截圖 -->

---
## 6.效能量測:
* **使用平台:** <!-- 放圖位置：Paiza.IO 或本機測試環境截圖 -->
* **空間容量:** <!-- 填入記憶體用量 -->
* **耗費時間:** <!-- 填入執行時間 -->
---
## 7.申論及開發報告:

### 1.為什麼使用雙陣列環狀串列
**同時維護 rowHeads 與 colHeads 之後 查某一列或某一行的非零項都不用整張矩陣重掃 轉置與乘法也都能直接沿著行環跟列環走訪**

### 2.記憶體管理與深拷貝
**指標型類別若只做淺拷貝 解構時會重複釋放同一塊記憶體**
**抽成 clear 並在 operator= 先檢查自我指派 可以把回收邏輯集中管理 避免記憶體洩漏**

### 3.遭遇到的困難與解決方案:
* **問題:** 指標欄位名稱與維度變數容易混淆 像是把總行列數 r c 與單筆座標 tr tc 寫混 或是忘記把標頭指標指回自己
* **解決方案:** 明確區分 r c 與 tr tc 並先驗證邊界與非零條件再配置節點 建完後統一把尾端接回標頭

---
## 8.心得
   這次寫稀疏矩陣最大的收穫是把雙向環狀指標的串接順序搞清楚<br>
   每新增一顆節點都要同時顧好列環與行環 只要少連一條就會在走訪或解構時出事<br>
   雖然前期除錯花了不少時間 但跑通之後對 C++ 物件生命週期與記憶體管理真的比以前清楚很多<br>
---
