该文档主要用户对**`SJH - Android Client`**的优化方案和策略。

## Code Style / 代码规范&习惯
 - private修饰变量前缀加m，例如：private int mCount;
 - static修饰变量前缀加s，例如：static String sName;
 - const常量为大写，例如：private final static int DEFAULT_TIME;
 - xml布局文件命名为：activity_topic, fragment_feed, layout_loading, dialog_selector等
 - 控件id一般为操作大领域-小领域-控件类型，例如：car_wheel_btn;
 - 注意**尽量不要出现Magic number/Hard code**，例如:  
``` 
    intent.putExtra("erp", erpValues); // 建议写成:
    static final String EXTRA_ERP = "erp;   
    intent.putExtra(EXTRA_ERP, erpValues);

    textview.setTextSize(14); //建议写成:
    static final int DEFAULT_TEXT_SIZE = 14;
    textview.setTextSize(DEFAULT_TEXT_SIZE);
```
 - 请勿保留无用的注释掉的代码，多余的注释代码会影响阅读代码的效率（颜色和行参吃不齐），如果需要找到以前的代码可以通过`git log [FILENAME]`即可，或者在Android Studio里面右键--GIT--git history即可查看历史。
 - 未完成的功能/实现方案含有trick的代码需要加上 `TODO` 标签。 
 - Android Studio 自带有word check单词检查功能，对于有波浪线并且错误的单词建议修改。
 - 函数的命名尽量是如果是涵盖所有的实现内容，比如`buyCar()`, 该函数仅包含买车的所有实现，尽量不要出现其他的功能实现，当然可以包含准备买车的一些检查等。



## Architecture / 基本结构
![image](https://cloud.githubusercontent.com/assets/14801837/23258443/41c05e0a-fa03-11e6-8797-c58f1ccd5253.png)
- 其中说明几点：
 - 自上向下不能存在任何依赖关系，从上而下或者同层可以存在依赖关系。
 - 同层级如果能够依靠Dagger解耦就尽量解耦。
 - 其中Application层将按照功能视图相关、CustomView、Service进行分包。
 - 现在的package也将按照这个结构进行分包。
 - 在项目壮大将会给部分module分成一个git submodule来管理

## Network & Protocol  / 网络协议处理
### RxJava
RxJava是一个在 Java VM 上使用可观测的序列来组成异步的、基于事件的程序的库，主要特性有以下几点：
 - 灵活的线程切换
 - 强大的多种操作符功能
 - 方便的绑定页面的生命周期
 - 单一的数据类型，强大的异步回调

> 参考文档：[给 Android 开发者的 RxJava 详解](http://gank.io/post/560e15be2dca930e00da1083)   
> GITHUB：[ReactiveX/RxJava](https://github.com/ReactiveX/RxJava)

### Retrofit
Retrofit 是`Square`公司开发的一个网络库，能完美的和Okhttp配合完成绝大部分的网络场景，同时能够和RxJava进行结合让网络请求变得非常简便。   
**使用参考：**
```
    @GET("/api/userInfo")
    Observable<UserInfo> getUserInfo(@Field("id") String uid);

    @POST("/api/file")
    Observable<HttpResult> uploadFile(@Part("file") RequestBody file);
    
    // 结合RxJava
    apiService.getUserInfo(mTargetUserId)
                .observeOn(AndroidSchedulers.mainThread())
                .subscribeOn(Schedulers.io())
                .subscribe(new ResultCallback<UserInfo>() {
                    @Override
                    protected void onFailure(ApiException e) {
                        // Do something.
                    }

                    @Override
                    protected void onSuccess(UserInfo userInfo) {
                        // Do something.
                    }
                })
```

> 参考文档：[快速Android开发系列网络篇之Retrofit](http://www.cnblogs.com/angeldevil/p/3757335.html)   
> GITHUB：[Square/retrofit](https://github.com/square/retrofit)

### ButterKnife
ButterKnife是一个View注入的插件，对比于现在的我们所使用Annotation来说，ButterKnife所使用的apt在编译时候生成view的注释代码大大加快了在运行时候通过注解反射来绑定View的时间，可以通过Android Studio插件进行一键来生成View的绑定。  
![d2](https://cloud.githubusercontent.com/assets/14801837/23286494/df856c4c-fa72-11e6-965c-9064ae7adbee.gif) 
**使用参考：**
```
@Bind(R.id.toolbar)
Toolbar toolbar;

@OnClick(R.id.click_btn)
public void commit() {
 // Do something.
}
```
> 参考文档：[Butterknife docs](http://jakewharton.github.io/butterknife/)   
> GITHUB：[JakeWharton/butterknife](https://github.com/JakeWharton/butterknife)

## Others tip / 其他提示
- 在开发中尽量用Gradle/Jar导入项目，可以省去Java类的编译时间。
- 一些通用性的View尽量去封装处理，比如咱们的`我的`个人信息里面有多个item是可以复用在多个个人信息页中。

