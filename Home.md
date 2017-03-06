常用问题及解决方法：

1.编译或运行时报错：重复引用v4包
Multi dex files define Landroid/support/v4...

最简单的办法:
把app和ZBbLibrary的gradle里的
compile fileTree(dir: 'libs', include: ['*.jar'])
改成
provided fileTree(include: ['*.jar'], dir: 'libs')

https://github.com/TommyLemon/Android-ZBLibrary/issues/8

其它办法：
https://my.oschina.net/tommylemon/blog/665242


2.其它
https://my.oschina.net/tommylemon/blog/665242