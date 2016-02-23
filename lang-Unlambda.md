Unlambda
========
* [[f(x)を2回実行してxを返す|lang Unlambda#fxを2回実行してxを返す]]

-----------------------------------------
##f(x)を2回実行してxを返す
前者の実行結果: http://ideone.com/umGJUG  
後者の実行結果: http://ideone.com/yA8RvF  
```Unlambda
# 直接的にやる場合(fを2つ、xを3つ記述する必要がある)
# k( x )( k( f( x ) )( f( x ) ) )
``k .x ``k `.f.x `.f.x
    
# テクニカル(fもxも1つずつ記述すればよい)
#  s( i )( s( s )( i )( f ) )( k( x ) )
```si```ssi.f`k.x
```