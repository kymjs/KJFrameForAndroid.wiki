#UILibrary模块简介
UILibrary包含了一个Activity(Fragment)继承链。在通常的开发中，我们经常把数据初始化、findview、控件的显示等等的方法都写在onCreate中，这样会造成onCreate方法过于臃肿，而使用MVC模块的基类Activity(Fragment)可以轻松解决这个问题。<br>

基类中各个方法的调用顺序：<br>
setRootView(); //用于调用setContent()；<br>
@BindView //setRootView执行后将会执行注解绑定<br>
initDataFromThread();（执行在异步，用于做耗时操作） <br>
threadDataInited();（initDataFromThread() 执行完成后将会回调） <br>
initData(); //用于初始化数据<br>
initWidget(); //用于设置控件内容<br>
registerBroadcast(); //用于注册广播与上下文菜单<br>

##还有更多惊喜
使用UILibrary，你可以只需要一行代码就完成控件的findview并设置点击事件，就像下面的示例，只需要添加@BindView注解就能实现了。<br>
同时框架中自带了少量开发中所必须的自定义控件，例如上下拉ScrollView，圆形ImageView等。具体用法可以查看Demo中的使用。

##基类使用演示
```java
		public class TabExample extends KJActivity {
			@BindView(id = R.id.bottombar_content1)
			public RadioButton mRbtn1;
			@BindView(id = R.id.bottombar_content2, click = true)
			private RadioButton mRbtn2;

			@Override
			public void setRootView() {
				setContentView(R.layout.aty_tab_example);
			}
			
			@Override
			protected void initWidget() {
				super.initWidget();
				mRbtn1.setText("widget clicked listener");
			}

			@Override
			public void widgetClick(View v) {
				super.widgetClick(v);
				switch (v.getId()) {
				case R.id.bottombar_content1:
				ViewInject.toast("clicked mRbtn1");
					break;
				case R.id.bottombar_content2:
				ViewInject.toast("clicked mRbtn2");
					break;
				}
			}
		}
```