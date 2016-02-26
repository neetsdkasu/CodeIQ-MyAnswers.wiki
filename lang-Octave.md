Octave
======
※ CodeIQの実行くんはIDEONEと違い標準入力を取得できないのでOctaveで解ける問題は限りがある。

----------------------------------------
* [[IDEONEで標準入力を取得する方法|lang Octave#IDEONEで標準入力を取得する方法]]

----------------------------------------
##IDEONEで標準入力を取得する方法
http://ideone.com/JGpyqE  
```Octave
s = fileread(strcat("/proc/", num2str(getppid()), "/fd/0"))
```
IDEONEではコードをOctaveの標準入力として実行しているため　　
標準入力欄に入力した文字列はOctaveを呼び出す親プロセスの標準入力となり、子プロセスであるOctaveからでは取得できない  
そのため、Octaveに備わる標準入力取得関数(`input`や`scanf`など)では取得できず  
また、当然ながら`/dev/stdin`からも取得はできない(`/dev/stdin`からはコード本体しか取得できない)  
