=================
#[![logo](https://github.com/kymjs/KJFrameForAndroid/blob/master/KJLibraryExample/res/drawable-xhdpi/ic_launcher.png)](https://github.com/kymjs/KJFrameForAndroid)KJFrameForAndroid
[![Android Arsenal](http://img.shields.io/badge/Android%20Arsenal-KJFrameForAndroid-blue.svg?style=flat)](http://android-arsenal.com/details/1/836)
[![BlackDuck OpenHUB](https://www.openhub.net/p/KJFrameForAndroid/widgets/project_thin_badge.gif)](https://www.openhub.net/p/KJFrameForAndroid)
[![OpenSourceLab](https://www.kymjs.com/image/logo_s.png)](http://www.kymjs.com/)<br>

## KJFrameForAndroid简介
* KJFrameForAndroid * 又叫KJLibrary，是一个android的orm 和 ioc 框架。同时封装了android中的Bitmap与Http操作的框架，使其更加简单易用；<br>
KJFrameForAndroid的设计思想是通过封装Android原生SDK中复杂的复杂操作而达到简化Android应用级开发，最终实现快速而又安全的开发APP。我们提倡用最少的代码，完成最多的操作，用最高的效率，完成最复杂的功能。<br>

## KJFrameForAndroid 相关链接
* QQ 群：[257053751](http://jq.qq.com/?_wv=1027&k=WoM2Aa)(群1(已满))，[201055521](http://jq.qq.com/?_wv=1027&k=MBVdpK)(群2)<br>
* 更多我的开源项目: [开源实验室](http://www.kymjs.com/)
* 我的博客: http://blog.kymjs.com/
* 关于我: [张涛就是我](http://blog.kymjs.com/about)

## 使用方法
1、复制jar包 [KJFrameForAndroid_v2.x](https://github.com/kymjs/KJFrameForAndroid/tree/master/binrary) 到你工程的/libs目录中.<br>
2、查看各个模块的使用帮助<br>
		[MVC模块](https://github.com/kymjs/KJFrameForAndroid/wiki/UILibrary_cn)<br>
		[Bitmap加载](https://github.com/kymjs/KJFrameForAndroid/wiki/BitmapLibrary_cn)<br>
		[Http请求](https://github.com/kymjs/KJFrameForAndroid/wiki/HttpLibrary_cn)<br>
		[数据库模块](https://github.com/kymjs/KJFrameForAndroid/wiki/DBLibrary_cn)<br>
3、更多在实际项目中使用的Demo: [音乐播放器](https://github.com/KJFrame/KJMusic) [爱看博客客户端](https://github.com/KJFrame/KJBlog) <br>
*注，KJFrameForAndroid最低支持3.0版本，并需要在AndroidManifest.xml 中声明如下权限*
```xml
<uses-permission android:name="android.permission.INTERNET" />
<uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" />
```

##License
```
 Copyright (C) 2014, 张涛.
 
 Licensed under the Apache License, Version 2.0 (the "License");
 you may not use this file except in compliance with the License.
 You may obtain a copy of the License at

       http://www.apache.org/licenses/LICENSE-2.0

 Unless required by applicable law or agreed to in writing, software
 distributed under the License is distributed on an "AS IS" BASIS,
 WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 See the License for the specific language governing permissions and
 limitations under the License.
 ```