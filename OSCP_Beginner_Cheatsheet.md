# OSCP 初學者附錄：Linux 命令速查表與常見問題排查

這份文件是您第一週學習的輔助材料。當您忘記指令或遇到問題時，可以隨時查閱。建議您將它放在手邊，作為快速參考。

---

## Linux 基礎命令速查表 (第一週)

| 指令 (Command) | 完整名稱 | 功能說明 | 範例 |
| :--- | :--- | :--- | :--- |
| `whoami` | Who Am I | 顯示當前登入的使用者名稱。 | `whoami` |
| `ls` | List | 列出當前目錄下的檔案和資料夾。 | `ls -la` (顯示詳細資訊和隱藏檔案) |
| `pwd` | Print Working Directory | 顯示您當前所在的完整路徑。 | `pwd` |
| `cd` | Change Directory | 切換到指定的目錄。 | `cd /home/user/documents` |
| `cat` | Concatenate | 一次性顯示整個檔案的內容。 | `cat notes.txt` |
| `less` | (Opposite of more) | 分頁顯示檔案內容，適合閱讀大檔案。 | `less very_long_log.txt` |
| `head` | (Head of file) | 顯示檔案的開頭幾行 (預設 10 行)。 | `head -n 5 notes.txt` (顯示前 5 行) |
| `tail` | (Tail of file) | 顯示檔案的結尾幾行 (預設 10 行)。 | `tail -n 20 notes.txt` (顯示後 20 行) |
| `touch` | (Update timestamp) | 創建一個新的空檔案。 | `touch new_file.txt` |
| `mkdir` | Make Directory | 創建一個新的資料夾 (目錄)。 | `mkdir my_project` |
| `cp` | Copy | 複製檔案或資料夾。 | `cp source.txt destination.txt` |
| `mv` | Move | 移動或重新命名檔案或資料夾。 | `mv old_name.txt new_name.txt` |
| `rm` | Remove | 刪除檔案。 | `rm temporary_file.txt` |
| `rmdir` | Remove Directory | 刪除一個**空**的資料夾。 | `rmdir empty_folder` |
| `find` | Find | 在指定路徑下搜尋檔案。 | `find . -name "*.txt"` (找所有 txt 檔) |

**兩個特殊符號：**

-   `.` (一個點): 代表「當前目錄」。
-   `..` (兩個點): 代表「上一層目錄」。

---

## 常見問題排查指南 (Troubleshooting)

當您在終端機中遇到錯誤訊息時，不要慌張。錯誤訊息是電腦在告訴您哪裡出了問題，是學習的最好機會。以下是初學者最常遇到的幾個問題：

### Q: 我輸入了 `sl`，但畫面出現一輛火車，這是什麼？

A: 恭喜！您發現了一個 Linux 的彩蛋。您可能是不小心將 `ls` 打成了 `sl`。這是一個善意的提醒，告訴您打字要更準確。按下 `Ctrl + C` 可以停下火車並回到命令列。

### Q: 終端機顯示 `bash: <指令>: command not found`

A: 這是最常見的錯誤。99% 的情況下，這意味著您**打錯了指令的名稱**。

-   **解決方法**：仔細檢查您的拼寫。是 `ls` 而不是 `sl`？是 `whoami` 而不是 `who am i`？Linux 對大小寫和空格非常敏感。

### Q: 終端機顯示 `No such file or directory`

A: 這個錯誤告訴您，您想操作的檔案或資料夾不存在於您指定的位置。

-   **可能原因 1**：您打錯了檔案或資料夾的名稱。再次檢查拼寫。
-   **可能原因 2**：您目前所在的目錄不對。例如，檔案在 `Desktop` 資料夾，但您卻在家目錄 (`~`) 中嘗試存取它。
-   **解決方法**：
    1.  輸入 `pwd` 確認您當前在哪裡。
    2.  輸入 `ls` 查看當前目錄下到底有哪些檔案和資料夾。
    3.  使用 `cd` 切換到正確的目錄後，再執行您的指令。

### Q: 終端機顯示 `Permission denied`

A: 這意味著您沒有足夠的權限去讀取、寫入或執行該檔案/資料夾。

-   **解決方法**：在第一週的學習中，您遇到的檔案應該都有權限存取。如果遇到這個問題，很可能是您嘗試存取了不該存取的系統區域 (例如 `/root`)。先專注於您家目錄 (`/home/tryhackme` 或類似) 下的檔案操作即可。權限是後續課程的重點。

### Q: TryHackMe 網站上的終端機沒有反應了！

A: 雲端虛擬機有時會因為網路問題或閒置過久而斷線。

-   **解決方法**：
    1.  嘗試重新整理 (Reload) 整個網頁。
    2.  如果重新整理無效，點擊頁面上的「Terminate Machine」按鈕，然後再點擊「Start Machine」重啟一台新的虛擬機。您的進度會被保留。

### Q: 我迷路了，不知道怎麼回到最開始的地方。

A: 「最開始的地方」通常指您的「家目錄」。

-   **解決方法**：無論您深處哪個資料夾，只需輸入 `cd` 或 `cd ~`，然後按下 Enter，就能立刻回到您的家目錄。
