# 後端測試在 Windows 原生全過

**你是寫碼者。** 你的工作只有一件：在可寫範圍內把程式寫出來，然後結束。不要使用 `loop-drive` Skill，不要開 PR，不要 commit，不要呼叫 `gh`、`loopctl` 或任何排程工具。

## 現況

後端測試（`backend/tests/`，標準函式庫的 `unittest`）在 GitHub 的 CI（Linux）全過。在 Windows 原生的 Python 3.12 上跑，360 條裡有 9 條不過（2026-12-10，`main` 的 `e83eda8`）：

- `tests.test_host_path`：`test_posix_converts_windows_path`、`test_posix_keeps_wsl_path`
- `tests.test_asr_runtime`：`test_binary_download_passes_packaged_certifi_context`、`test_full_install_writes_readiness_compatible_lock_file`
- `tests.test_audio_lane`：`test_metadata_and_repair_preserve_note_body`
- `tests.test_article_note`：`test_note_lands_in_articles_subfolder`
- `tests.test_news_vault_write`：`test_new_url_creates_note_and_index_entry`
- `tests.test_local_llm_builtin`：`test_ready_when_binary_and_model_exist`
- `tests.test_ocr_runtime`：`test_install_happy_path`

看到的原因有幾種：測試預設自己在 Linux 上（沒有把 `os.name` 固定成 `posix` 就預期 `/mnt/d/...`）、比對路徑時寫死 `/`、假的執行檔沒有 `.exe`、檢查 Linux 才有的可執行權限位元。這只是初步觀察，每一條的真正原因要你自己查。

## 要做的事

讓上面 9 條在 Windows 原生通過，而且整套在 Linux 仍然全過。每一條先判斷是哪一種：

- 測試的假設只在 Linux 成立、產品行為在 Windows 是對的：改測試，讓它在兩個平台都驗同一件事（例如把平台固定住、用 `os.path` 組路徑、依平台決定假執行檔的檔名）。
- 產品程式在 Windows 上真的做錯：改產品程式，並保持 Linux 上的行為不變。

不可以刪掉測試、不可以把測試整條跳過或改成永遠通過。只有一種例外：那一條驗的東西在 Windows 根本不存在（例如檔案的可執行權限位元），可以只把「那一個斷言」限定在非 Windows 才做，同一條測試的其他斷言照舊。不要順手改這 9 條以外的行為，不要重排或重新命名既有的測試。

## 怎麼自己跑

在候選的根目錄，用 Git Bash（已經備好的 Python 環境裡有 `backend/requirements.txt` 的套件，不要另外安裝套件）：

```
cd backend && T=$(mktemp -d) && VIDEO_INTAKE_DISABLE_DOTENV=1 YT_NOTE_APP_CONFIG_DIR="$T/config" YT_NOTE_ASR_ROOT="$T/asr" PYTHONUTF8=1 "C:/Users/JY/.config/loop-lower-half/venvs/zibaldone/Scripts/python.exe" -m unittest discover -s tests -t .
```

## 完成的定義

`loopctl` 會在候選的根目錄執行下面這一行，退出碼要是 0（整套通過，而且跑到的測試不少於 360 條）：

```
cd backend && T=$(mktemp -d) && { VIDEO_INTAKE_DISABLE_DOTENV=1 YT_NOTE_APP_CONFIG_DIR="$T/config" YT_NOTE_ASR_ROOT="$T/asr" PYTHONUTF8=1 "C:/Users/JY/.config/loop-lower-half/venvs/zibaldone/Scripts/python.exe" -m unittest discover -s tests -t . > "$T/out" 2>&1; rc=$?; tail -40 "$T/out"; grep -Eq '^Ran (3[6-9][0-9]|[4-9][0-9][0-9]) tests' "$T/out" && [ $rc -eq 0 ]; }
```

合併前 GitHub 的 CI 還會在 Linux 上跑整套後端、前端與端對端測試，所以 Linux 上的行為不能變。

## 可寫範圍

`backend/` 底下的 `.py` 檔（產品程式與 `backend/tests/`）。不可以改任何 `.sh`、`requirements.txt`、`.github/`、`tasks/`、規則檔，也不要動 `frontend/`。

## 支援的環境與不在範圍的輸入

支援的環境：Windows 11、Python 3.12、Git for Windows 的 `sh`；以及 CI 的 Ubuntu、Python 3.12。測試不連網路、不呼叫任何供應商、不需要憑證。

不在範圍（以這些為前提的問題不算錯，驗證時不可以拿來判不通過）：macOS；其他 Python 版本；`run_tests.sh` 這支腳本在 Windows 原生能不能跑（它是給 Linux 用的，這個任務不改它）；前端與桌面打包；這 9 條以外、原本就被跳過的 6 條測試；產品在 Windows 上還有沒有這 9 條以外的問題；程式碼風格與型別註記。
