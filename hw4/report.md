# 41443124 金廷臻
---
## HW4: Sparse Matrix Class (Doubly-Linked Circular Lists)
---

## 1. 解題說明

<img width="1456" height="1082" alt="螢幕擷取畫面 2026-12-30 075835" src="https://github.com/user-attachments/assets/482f3f66-bb7a-4e6f-8e77-24cd87d89616" />
<img width="1370" height="382" alt="螢幕擷取畫面 2026-12-30 075912" src="https://github.com/user-attachments/assets/c760163e-cfa9-4e40-b2f9-879aecae3b03" />
<img width="1350" height="1016" alt="螢幕擷取畫面 2026-12-30 075935" src="https://github.com/user-attachments/assets/e487bc4b-456f-4cf0-97ec-d897aeabec0c" />

**這次作業要實作稀疏矩陣 Sparse Matrix 類別**
**底層採用雙陣列環狀鏈結串列維護列環與行環**
**操作介面改為互動式選單 0 到 9 支援鍵盤輸入 A B 雙格式顯示 加減乘 轉置 複製與指派 以及 av 時間統計**

---

### 1-1. 雙陣列環狀標頭與雙格式輸出

**每列與每行各自擁有標頭節點 rowHeads 與 colHeads**
* **空列或空行的標頭節點指標指回自己**
* **輸出時同時提供三元組格式 operator<< 與表格格式 printTable**
* **主程式以選單循環操作 避免單次輸入卡在 EOF**

---

### 1-2. 類別分工與介面

**程式分為節點類別與矩陣類別**
1. **`MatrixNode<T>`** 儲存 row col value 與 rowLink colLink
2. **`Matrix<T>`** 負責 initHead clear insertOrAdd readFromKeyboard print printTable 建構解構子與各項運算

---

## 2. 解題策略

**1. 以 initHead 建立行列標頭自環 並在 clear 集中回收所有節點與標頭陣列**

**2. 鍵盤輸入依 rows cols nn 與三元組建構 同座標累加 抵銷為零則從雙環移除**

**3. 複製建構子與指派運算子深拷貝節點 並用 colTails 閉合各行環**

**4. 運算函式以雙指標合併或內積產生結果 並回傳至選單顯示**

**5. 主程式使用 clock 累加各運算耗時 供選項 9 查詢 av 統計**

---

## 3. Algorithm Design & Programming

<!-- 放圖位置：程式架構與選單流程截圖 -->

### 完整程式碼

```cpp
#include <iostream>   // 標準輸入輸出串流
#include <ctime>      // 使用 clock 與 CLOCKS_PER_SEC 量測耗時
using namespace std;

// 前向宣告 Matrix 樣板類別 讓 MatrixNode 宣告 friend
template <class T>
class Matrix;

// 稀疏矩陣節點類別 儲存單一非零元素與列行環狀指標
template <class T>
class MatrixNode {
    friend class Matrix<T>; // 允許 Matrix 直接存取節點私有成員

private:
    int row;                // 元素列索引
    int col;                // 元素行索引
    T value;                // 元素數值
    MatrixNode<T>* rowLink; // 列方向環狀指標
    MatrixNode<T>* colLink; // 行方向環狀指標

public:
    // 預設建構子 建立標頭節點
    MatrixNode() : row(0), col(0), value(T()), rowLink(NULL), colLink(NULL) {}
    // 帶參數建構子 建立一般非零節點
    MatrixNode(const int& r, const int& c, T v, MatrixNode<T>* R, MatrixNode<T>* C)
        : row(r), col(c), value(v), rowLink(R), colLink(C) {}
};

// 稀疏矩陣類別 以雙陣列環狀標頭維護十字鏈結串列
template <class T>
class Matrix {
private:
    int rows;                 // 總列數
    int cols;                 // 總行數
    MatrixNode<T>** rowHeads; // 列標頭陣列
    MatrixNode<T>** colHeads; // 行標頭陣列

    // 釋放所有資料節點與行列標頭 避免記憶體洩漏
    void clear() {
        if (rowHeads != NULL) {
            for (int i = 0; i < rows; ++i) {
                MatrixNode<T>* head = rowHeads[i];
                if (head == NULL) continue;

                // 沿第 i 列環狀串列逐一刪除資料節點
                MatrixNode<T>* cur = head->rowLink;
                while (cur != head) {
                    MatrixNode<T>* next = cur->rowLink;
                    delete cur;
                    cur = next;
                }
                delete head; // 釋放列標頭
            }
            delete[] rowHeads;
            rowHeads = NULL;
        }

        if (colHeads != NULL) {
            for (int j = 0; j < cols; ++j) {
                delete colHeads[j]; // 釋放行標頭
            }
            delete[] colHeads;
            colHeads = NULL;
        }

        rows = 0;
        cols = 0;
    }

    // 依座標插入或累加 數值抵銷為零時從列環與行環移除
    void insertOrAdd(int r, int c, T val) {
        if (val == T() || r < 0 || r >= rows || c < 0 || c >= cols) return; // 略過零值與越界

        // 在第 r 列找到第一個 col >= c 的位置
        MatrixNode<T>* rPrev = rowHeads[r];
        MatrixNode<T>* rCur = rPrev->rowLink;
        while (rCur != rowHeads[r] && rCur->col < c) {
            rPrev = rCur;
            rCur = rCur->rowLink;
        }
        // 同座標已存在則累加 歸零時從列環與行環卸除
        if (rCur != rowHeads[r] && rCur->col == c) {
            rCur->value += val;
            if (rCur->value == T()) {
                rPrev->rowLink = rCur->rowLink; // 自列環移除
                MatrixNode<T>* cPrev = colHeads[c];
                MatrixNode<T>* cCur = cPrev->colLink;
                while (cCur != colHeads[c] && cCur != rCur) {
                    cPrev = cCur;
                    cCur = cCur->colLink;
                }
                if (cCur == rCur) {
                    cPrev->colLink = rCur->colLink; // 自行環移除
                }
                delete rCur;
            }
            return;
        }

        // 建立新節點並接回第 r 列
        MatrixNode<T>* node = new MatrixNode<T>(r, c, val, rCur, NULL);
        rPrev->rowLink = node;

        // 在第 c 行找到正確位置並接回行環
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
    // 預設建構子
    Matrix() : rows(0), cols(0), rowHeads(NULL), colHeads(NULL) {}

    // 指定維度建構子
    Matrix(int r, int c) : rows(0), cols(0), rowHeads(NULL), colHeads(NULL) {
        if (r > 0 && c > 0) initHead(r, c);
    }

    // 初始化行列標頭環狀串列 讓每個空標頭指回自己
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

    // 解構子
    ~Matrix() {
        clear();
    }

    // 複製建構子 深拷貝來源矩陣並重建列環與行環
    Matrix(const Matrix<T>& a) : rows(0), cols(0), rowHeads(NULL), colHeads(NULL) {
        if (a.rows <= 0 || a.cols <= 0 || a.rowHeads == NULL || a.colHeads == NULL) return;

        initHead(a.rows, a.cols);
        MatrixNode<T>** colTails = new MatrixNode<T>*[cols]; // 記錄各行尾端加速串接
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

    // 指派運算子 排除自我指派後清除舊資料並深拷貝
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

    // 計算非零元素個數
    int nonZeroCount() const {
        if (rowHeads == NULL) return 0;
        int cnt = 0;
        for (int i = 0; i < rows; ++i) {
            MatrixNode<T>* head = rowHeads[i];
            if (head == NULL) continue;
            MatrixNode<T>* cur = head->rowLink;
            while (cur != head) {
                ++cnt;
                cur = cur->rowLink;
            }
        }
        return cnt;
    }

    // 三元組格式輸出 供 operator<< 呼叫
    void print(ostream& os) const {
        os << "[三元組格式 operator<<]\n";
        os << rows << " " << cols << "\n";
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

    // 表格格式輸出 以 tab 對齊印出完整二維矩陣
    void printTable(ostream& os) const {
        os << "[表格格式 printTable]\n";
        if (rowHeads == NULL || rows <= 0 || cols <= 0) return;

        for (int i = 0; i < rows; ++i) {
            MatrixNode<T>* head = rowHeads[i];
            MatrixNode<T>* cur = (head != NULL) ? head->rowLink : NULL;
            for (int j = 0; j < cols; ++j) {
                T val = T();
                if (head != NULL && cur != head && cur->col == j) {
                    val = cur->value;
                    cur = cur->rowLink;
                }
                os << val << "\t";
            }
            os << "\n";
        }
    }

    // 鍵盤輸入 讀取 rows cols nn 後接 nn 筆 row col value
    void readFromKeyboard(istream& is) {
        int r, c, nn;
        if (!(is >> r >> c >> nn)) return;
        initHead(r, c);
        for (int k = 0; k < nn; ++k) {
            int tr, tc;
            T val;
            if (!(is >> tr >> tc >> val)) break;
            insertOrAdd(tr, tc, val);
        }
    }

    // 輸入運算子 委派給 readFromKeyboard
    friend istream& operator>>(istream& is, Matrix<T>& m) {
        m.readFromKeyboard(is);
        return is;
    }

    // 輸出運算子 委派給 print
    friend ostream& operator<<(ostream& os, const Matrix<T>& m) {
        m.print(os);
        return os;
    }

    // 轉置運算 沿行環走訪並交換列行座標重建十字環狀串列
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

    // 矩陣加法 逐列雙指標合併 總和為零則不建節點
    Matrix<T> operator+(const Matrix<T>& b) const {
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
            while (curA != headA) { // 補齊 A 剩餘非零節點
                int c = curA->col;
                MatrixNode<T>* node = new MatrixNode<T>(i, c, curA->value, res.rowHeads[i], res.colHeads[c]);
                rowTail->rowLink = node;
                rowTail = node;
                colTails[c]->colLink = node;
                colTails[c] = node;
                curA = curA->rowLink;
            }
            while (curB != headB) { // 補齊 B 剩餘非零節點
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

    // 矩陣減法 逐列雙指標相減 B 獨有元素需變號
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
            while (curA != headA) { // 補齊 A 剩餘非零節點
                int c = curA->col;
                MatrixNode<T>* node = new MatrixNode<T>(i, c, curA->value, res.rowHeads[i], res.colHeads[c]);
                rowTail->rowLink = node;
                rowTail = node;
                colTails[c]->colLink = node;
                colTails[c] = node;
                curA = curA->rowLink;
            }
            while (curB != headB) { // 補齊 B 剩餘非零節點並變號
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

    // 矩陣乘法 以 A 的列環搭配 B 的行環計算內積
    Matrix<T> operator*(const Matrix<T>& b) const {
        Matrix<T> res;
        if (cols != b.rows || rowHeads == NULL || b.colHeads == NULL) {
            return res;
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

// 印出精簡互動選單
void printMenu() {
    cout << "1. 鍵盤輸入 A  2. 鍵盤輸入 B\n";
    cout << "3. 顯示 A B    4. A + B       5. A - B\n";
    cout << "6. A * B       7. A 轉置      8. 測複製與指派\n";
    cout << "9. 查看 av 統計               0. 離開\n";
    cout << "選項: ";
}

// 顯示矩陣雙格式輸出
void showMatrix(const char* title, const Matrix<int>& m) {
    cout << "--- " << title << " ---\n";
    cout << m;
    m.printTable(cout);
}

// 主程式 互動式選單與 av 耗時統計
int main(void) {
    Matrix<int> A, B;
    double sumAddTime = 0.0;
    int cntAdd = 0;
    double sumSubTime = 0.0;
    int cntSub = 0;
    double sumMulTime = 0.0;
    int cntMul = 0;
    double sumTransTime = 0.0;
    int cntTrans = 0;

    int choice = -1;
    while (true) {
        printMenu();
        if (!(cin >> choice)) break;
        if (choice == 0) break;

        if (choice == 1 || choice == 2) {
            cout << "輸入 rows cols nn 與三元組: ";
            clock_t s = clock();
            if (choice == 1) cin >> A;
            else cin >> B;
            clock_t e = clock();
            cout << "輸入完成 需時: " << (double)(e - s) / CLOCKS_PER_SEC << "s\n";
        } else if (choice == 3) {
            showMatrix("A", A);
            showMatrix("B", B);
        } else if (choice == 4) {
            clock_t s = clock();
            Matrix<int> res = A + B;
            clock_t e = clock();
            double dt = (double)(e - s) / CLOCKS_PER_SEC;
            sumAddTime += dt;
            ++cntAdd;
            cout << "A + B 需時: " << dt << "s\n";
            showMatrix("A + B", res);
        } else if (choice == 5) {
            clock_t s = clock();
            Matrix<int> res = A - B;
            clock_t e = clock();
            double dt = (double)(e - s) / CLOCKS_PER_SEC;
            sumSubTime += dt;
            ++cntSub;
            cout << "A - B 需時: " << dt << "s\n";
            showMatrix("A - B", res);
        } else if (choice == 6) {
            clock_t s = clock();
            Matrix<int> res = A * B;
            clock_t e = clock();
            double dt = (double)(e - s) / CLOCKS_PER_SEC;
            sumMulTime += dt;
            ++cntMul;
            cout << "A * B 需時: " << dt << "s\n";
            showMatrix("A * B", res);
        } else if (choice == 7) {
            clock_t s = clock();
            Matrix<int> AT = A.Transpose();
            clock_t e = clock();
            double dt = (double)(e - s) / CLOCKS_PER_SEC;
            sumTransTime += dt;
            ++cntTrans;
            cout << "A^T 需時: " << dt << "s\n";
            showMatrix("A^T", AT);
        } else if (choice == 8) {
            clock_t s = clock();
            Matrix<int> C = A;
            Matrix<int> D;
            D = A;
            clock_t e = clock();
            cout << "Copy C 與 Assign D 需時: " << (double)(e - s) / CLOCKS_PER_SEC << "s\n";
            showMatrix("Copy C", C);
            showMatrix("Assign D", D);
        } else if (choice == 9) {
            cout << "=== av 統計 ===\n";
            cout << "A 非零項: " << A.nonZeroCount() << "  B 非零項: " << B.nonZeroCount() << "\n";
            cout << "A + B 次數: " << cntAdd << "  av: " << (cntAdd ? sumAddTime / cntAdd : 0.0) << "s\n";
            cout << "A - B 次數: " << cntSub << "  av: " << (cntSub ? sumSubTime / cntSub : 0.0) << "s\n";
            cout << "A * B 次數: " << cntMul << "  av: " << (cntMul ? sumMulTime / cntMul : 0.0) << "s\n";
            cout << "A^T   次數: " << cntTrans << "  av: " << (cntTrans ? sumTransTime / cntTrans : 0.0) << "s\n";
        } else {
            cout << "無效選項\n";
        }
    }
    return 0;
}
```

---
## 4. 效能分析

**假設矩陣維度為 r x c 非零元素數量分別為 t1 與 t2 結果矩陣非零元素為 k**

| 函式或運算 | 時間複雜度 | 空間複雜度 | 說明 |
| --- | --- | --- | --- |
| initHead | O(r + c) | O(r + c) | 建立行列標頭與自環 |
| 複製建構子與指派運算子 | O(r + c + t) | O(r + c + t) | 深拷貝節點並重建行環 |
| Transpose | O(r + c + t) | O(r + c + t) | 沿行環走訪並交換行列座標 |
| operator+ 與 operator- | O(r + c + t1 + t2) | O(r + c + t1 + t2) | 逐列雙指標合併非零項 |
| operator* | O(r * c_b + t_total) | O(r + c_b + k) | 以列環與行環計算內積 |
| printTable | O(r * c) | O(1) | 依格印出完整二維表格 |

---
## 5. 測試與驗證

### 測試案例

| 測試案例 | 輸入參數 | 實際輸出 | 預期輸出 |
| --- | --- | --- | --- |
| 測試一 鍵盤輸入 |<img width="132" height="598" alt="image" src="https://github.com/user-attachments/assets/a91d55c0-0cc4-4966-985c-1cc8f6ab9f49" />|<img width="884" height="996" alt="image" src="https://github.com/user-attachments/assets/b76f50e0-31e3-441b-926a-43632d4970f6" />|
| 測試二 加減乘與轉置 | <img width="140" height="538" alt="image" src="https://github.com/user-attachments/assets/ac4748cd-7bd9-42c4-a109-a2efb9395cdb" />| <img width="504" height="556" alt="image" src="https://github.com/user-attachments/assets/3ce35633-e15b-4e7c-ab3f-f950ee03d57e" /><img width="510" height="556" alt="image" src="https://github.com/user-attachments/assets/20e0a512-bc02-420d-9660-baa99d0b35bd" /><img width="868" height="846" alt="image" src="https://github.com/user-attachments/assets/5e6dac24-3458-4e01-bec4-a21371ace2c7" />
| <!-- 放圖位置：運算結果截圖 --> |
| 測試三 複製與 av 統計 |<img width="176" height="654" alt="image" src="https://github.com/user-attachments/assets/0e2683c1-6631-4396-9f9d-f47266245395" />| <img width="564" height="922" alt="image" src="https://github.com/user-attachments/assets/94beee75-8be6-440d-be0b-d18189faf91e" />| <!-- 放圖位置：複製與 av 統計截圖 --> |

### 編譯與執行指令

```bash
g++ -std=c++17 hw4.cpp -o hw4
./hw4

```
<img width="1232" height="638" alt="image" src="https://github.com/user-attachments/assets/ec28866b-bd07-47fe-b63e-3adf21d6d1fe" />


---
## 6. 效能量測
<img width="1236" height="156" alt="image" src="https://github.com/user-attachments/assets/a66fa7a9-435a-43d3-8ea6-b7c85b2967c1" />

<img width="2298" height="86" alt="image" src="https://github.com/user-attachments/assets/dc364840-b926-4021-9407-cea3466de4de" />

<img width="570" height="74" alt="image" src="https://github.com/user-attachments/assets/ced54e1c-513b-42b9-a255-b9b87e9f4b8e" />

* **使用平台:PowerShell** 
* **空間容量:20.8KB** 
* **耗費時間:0.1219615秒**

---
## 7. 申論及開發報告

### 1. 互動選單與雙格式輸出
**原本靠 EOF 一次讀完在終端機互動時容易卡住 改用選單 0 到 9 後可分步輸入 A B 轉置 並同時檢視三元組與 printTable 表格**

### 2. 記憶體管理與相容性
**全檔使用 NULL 避免舊版編譯器不相容 標頭檔精簡為 iostream 與 ctime 並以 clear 與深拷貝維持指標安全**

### 3. 遭遇到的困難與解決方案
* **問題:** 樣板友元函式存取權限與互動輸入流程不一致
* **解決方案:** 由 print printTable 與 readFromKeyboard 封裝內部走訪 並讓 operator>> 與 operator<< 委派呼叫

---
## 8. 心得

這次把輸入輸出改成貼近實際執行畫面的互動選單後 除錯跟驗證都順很多<br>
同時看到三元組與表格兩種輸出也更容易確認轉置跟加減乘有沒有對齊<br>
經過這輪重寫 對 C++ 指標生命週期與介面設計更有概念了<br>
---
