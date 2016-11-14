Kmolab課程導引網誌

http://chiamingyen.github.io/kmolab/blog/tag/2016fallcp.html

班級課程倉儲

https://github.com/mdecourse/2016fallcpb 

課程採用ShareX來錄製影片

----------

Leo 用法 :

ctrl+u=up line

ctrl+d=down line

ctrl+r=right line

ctrl+l=left line

ctrl+b=python 程式

ctrl+i(intert)=create 節點

-----------

變更Proxy proxy.mde.tw   連接3128 
勾選近端網址不使用Proxy伺服器

-----------
#9/19上課內容(Week 2)

在網頁上Show出學號 
https://s40223201.github.io/

----------
#10/24上課內容(Week 7)

2016fallcpb 的分組資料在倉儲中的 w6_group.txt
而從學校修課系統下載的修課人員名條為 w6_list.txt
找出未納入分組的人員名單

data3 = open("w6_group.txt").read()

group = data3.splitlines()

result_g = []

registered = []

for line in group:

sline = line.split(",")[:-1]

[:-1]是刪除最後一位

for m in sline:

result_g.append(m)

print(result_g)

data = open("w6_list.txt").read()

reistered = data.splitlines()[:-1]

print(registered)

for i in registered :

if i not in result_g:

print(i)

----------
#10/31上課內容(Week 8)

cd tmp

git clone https://github.com/mdecourse/2016fllcp_hw

cd 2016fllcp_hw

git branch

用leo開yen.leo

在@edit pelicanconf.py 

改AUTHOR='40223201'

SITENAME = '2016Fall CPB 課程網誌 (虎尾科大MDE)'


找出未納入分組的人員名單

data2 = open("w6_group.txt").read()

group = data2.splitlines()

result_g = []

for i in group:

for j in i.split(",")[:-1]

[:-1]是刪除最後一位

result_g.append(j)

print(result_g)


data3 = open("w6_list.txt").read()

registered=data3.splitlines()

for m in registered:

if m not in result_g:

print(m)
----------
#11/14上課內容
leo editor

以程式方法管理資料

有從屬關係的樹狀架構

@edit與@button用法

ctrl+b用法

try:except:用法

網誌

web blog=Weblog(WWW->browser)

category

tag

search

date

pelican markdown html

下周上課前，到圖書館至少借一本與課程相關的書，並利用三個禮拜閱讀完畢，將心得寫在個人網誌上。