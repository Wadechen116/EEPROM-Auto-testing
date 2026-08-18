# EEPROM-Auto-testing
本文記錄 autotesting_eeprom_case（測資產生）與 E2pROM_Compiler（EEPROM 編譯器） 串接成自動化測試管線的設計概念、實作過程、測試結果、指令與已知問題。

---

## 附錄：檔案清單

```
autotesting_eeprom_case\
├── run_testcase.bat / .sh / .py    一鍵產生（--compile 可接編譯驗證）
├── compile_testcase.py             呼叫 console mode 編譯 + 驗證
├── iniforge\
│   ├── template.py                 參考檔 → 模板（位元組級保真解析）
│   ├── grouping.py                 群組 / addr pool / 筆數與釘選
│   ├── randomize.py                data 隨機化 + 重複性演算法
│   ├── generator.py                sensor / pgl / iqt 三種產生器
│   └── cli.py                      命令列
├── tests\test_iniforge.py          16 項回歸測試
├── README.md                       使用說明
└── test_program.md                 本文件

E2pROM_Compiler\E2pRom_Compiler\
├── Core\App\ConsoleMode.h / .cpp   參數解析、console I/O（新增）
├── App\E2pRom_Compiler.cpp / .h    CLI 偵測、RunConsole、DoMessageBox 覆寫
├── UI\Dialogs\MainDialog.cpp / .h  RunConsoleJob、隱藏視窗、跳過背景執行緒
├── UI\Dialogs\TabPage1.cpp / .h    三個 ...FromPath()、UiMessageBox
└── docs\
    ├── merge_rule.md               merge 規則與 header slot 定義
    └── console_mode.md             console mode 使用說明
```
