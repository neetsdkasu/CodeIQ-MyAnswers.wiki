Unlambda
========
* [[IDEONEでは標準入力を取得できない！？|lang Unlambda#ideoneでは標準入力を取得できない]]
* [[f(x)を2回実行してxを返す|lang Unlambda#fxを2回実行してxを返す]]

-----------------------------------------
##IDEONEでは標準入力を取得できない！？  
どうもソースコード自体が標準入力から入力されている感じ？  
  
input(stdin)に文字を書き込んだ場合(読み取られず、当然ながら表示できない)  
http://ideone.com/bOwDza  
ソースコードに続けて文字を書き込んだ場合(読み取り表示される)  
http://ideone.com/awlrhx  

-----------------------------------------
##f(x)を2回実行してxを返す
前者の実行結果: http://ideone.com/umGJUG  
後者の実行結果: http://ideone.com/yA8RvF  
```Unlambda
# 直接的にやる場合(fを2つ、xを3つ記述する必要がある)
# k( x )( k( f( x ) )( f( x ) ) )
``k.x``k`.f.x`.f.x
    
# テクニカル(fもxも1つずつ記述すればよい)
#  s( i )( s( s )( i )( f ) )( k( x ) )
```si```ssi.f`k.x
```