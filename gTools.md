# gTools Module
---
一般類工具函式集合模組

## d_stamp()
呼叫後回傳日期字串，例如： 2023-07-20-14:30:26

範例:  
```python
from sitTools import gTools as gt

gt.d_stamp()
```
執行結果:  
```
'2023-07-31 12:18:43'
```

## tar_file()
指定來源與目標的完整絕對路徑，呼叫後會將指定檔案壓縮為 .gz 格式的壓縮檔，並會在壓縮檔名上加入壓縮的日期字串。

範例:
```python
from sitTools import gTools as gt

gt.tar_file('/tmp/test_tar.txt', '/tmp/')
```
執行結果:
```bash
# ls -al /tmp | grep gz
-rw-r--r--  1 root root   210 Jul 31 15:26 test_tar.txt_20230731.tar.gz
```

## trc_file()
清空指定檔案內容，呼叫時在函式中帶入目標檔案的完整絕對路徑。

範例:
```python
from sitTools import gTools as gt

gt.trc_file('/tmp/test_tar.txt')
```

