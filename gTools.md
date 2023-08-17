# 一般常用工具模組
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

## s_mail()
自訂信件內容並傳送電子郵件，郵件內容以字典類型變數帶入函式中

範例:
```python
from sitTools import gTools as gt

send = {
    'smtp': '192.168.7.7', #環境內的 SMTP 伺服器主機名稱或 IP
    'from': 'test_sender@gmail.com', #寄件者
    'to': 'test_rcv@gmail.com', #收件者
    'subj': '[Alert] This is a test mail.', #信件主旨
    'Content': 'This mail is a test mail with content.', #信件主要內文
    'file_path': '/tmp/test_upload.bmp', #要上傳的本機檔案
    'file_name': 'Alert_show.bmp' #附件在 mail 中顯示的檔名
}

gt.s_mail(send)
```

## f_modifydays()
計算檔案最後修改時間至今有幾日

範例:
```python
from sitTools import gTools as gt

gt.f_modifydays(/tmp/test_func.txt)

```
## l_tolist()
讀取檔案內容並轉換為串列(list), 每一行做為一個串列元素

```python
from sitTools import gTools as gt

gt.l_tolist(/tmp/convert_2list.txt)
```
## csv_todict()
讀取 CSV 格式檔案並將內容轉換為字典類型變數

```python
from sitTools import gTools as gt

gt.csv_todict(/tmp/csv_2tict.csv)
```
## dt_check()
透過指定欄位可取得目前日期時間的相關數值.  
你可以指定要取得目前是幾點? 幾日? 禮拜幾? 幾月?  
可接受欄位: hour, day, week, month  
每次呼叫只能指定一個欄位  

```python
from sitTools import gTools as gt

gt.dt_check(day)
```

## f_rounding()
呼叫函式並帶入浮點數，取得指定位數四捨五入後的結果

```python
from sitTools import gTools as gt

gt.f_rounding(3.14159, 2)
```

## key_found()
呼叫函式在帶入的字典類型變數中尋找 key 值

```python
from sitTools import gTools as gt

test_dic = {
    'nmae': 'Joy',
    'gender': 'male',
    'city': 'New York'
}

gt.key_found(test_dic, 'Joy')
```

## read_ini()
讀取自定義的 ini 檔案並取得檔案內的設定值

```python
from sitTools import gTools as gt

gt.read_ini('/tmp/test.ini')
```

