Octave
======

----------------------------------------
##IDEONEで標準入力を取得する方法
```Octave
[~,s] = system(strcat("cat /proc/", num2str(getppid()), "/fd/0"))
```