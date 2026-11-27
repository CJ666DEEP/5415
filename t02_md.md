我先来了解一下项目结构和PDF 内容。
PDF 工具在 Windows 下需要用 PowerShell 方式调用。我来正确提取 T03 PDF的内容。
CLI可用了。现在提取 T03 PDF 的完整内容。
pypdf 可用，我来用它提取 PDF 文本。
PDF 已完整提取(33页)。现在我来读取 BMI02 项目现有的源码，好给你精确的“在哪个文件改什么”的指导。
PDF 已完整提取。这是Lab 03 (T03)的内容。我还需要看看 PDF里以截图形式呈现的几处关键代码(横屏布局 XML 和 About 对话框文案)，试着提取图片确认细节。
第27 页的横屏布局代码没有以图片嵌入，我需要查看几张关键截图来确认横屏布局和 About 对话框的具体内容。
PDF 已经完整读完了。我已经搞清楚这次要做什么。先给你画一张横屏布局的结构图，帮你直观理解。
读完了。这份 T03 「BMI enhanced」 PDF 一共33页，前面大部分是讲控件和事件处理(EditText、Checkbox、RadioButton、RatingBar、Toast/Snackbar 等)，这些是知识铺垫。真正要动手给BMI02 项目加的功能只有两个：

### 这次要加什么功能

**功能一：支持横屏显示(Support Landscape Display Mode)**
现在手机一横过来，"See BMI Report Now"按钮会跑到屏幕外看不到(PDF第25页讲的bug)。解决办法是新建一个 `res/layout-land/` 文件夹，专门放横屏版的布局，系统在手机横屏时会自动换用这里的布局。上面那张图就是横屏版主页的样子：图标放左边，输入框和按钮放右边。

**功能二：加一个「About BMI」按钮+弹窗(Dialog)**
主界面加一个按钮，点一下弹出一个对话框(AlertDialog)介绍 BMI 是什么。

### 一步步怎么做

#### 功能一：横屏支持(新建2个文件)

**第1步：新建 layout-land 文件夹**
在Android Studio 左侧 Project 视图(左上角切到"Android" 或"Project"模式)，右键 `app/src/main/res` -> New → Directory，输入名字：

```
layout-land
```

**第2步：新建横屏版主页 layout-land/activity_main.xml**
右键刚建的 `layout-land` 文件夹→ New → Layout resource file，文件名填 `activity_main`，根元素选 `androidx.constraintlayout.widget.ConstraintLayout`。然后把内容替换成下面这段(图标在左、输入在右，控件 id 必须和竖屏版一模一样)：

```xml
<?xml version="1.0" encoding="utf-8"?>
<androidx.constraintlayout.widget.ConstraintLayout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    xmlns:tools="http://schemas.android.com/tools"
    android:id="@+id/main"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    tools:context=".MainActivity">

    <!-- 1. BMI 五角星图片，放左边、垂直居中 -->
    <ImageView
        android:id="@+id/imageView"
        android:layout_width="150dp"
        android:layout_height="150dp"
        android:layout_marginStart="32dp"
        app:layout_constraintBottom_toBottomOf="parent"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintTop_toTopOf="parent"
        app:srcCompat="@drawable/icon_128" />

    <!-- 2. "Height (cm)"提示文字 -->
    <TextView
        android:id="@+id/textView"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:layout_marginStart="32dp"
        android:layout_marginTop="32dp"
        android:text="@string/bmi_height"
        android:textSize="20sp"
        app:layout_constraintStart_toEndOf="@+id/imageView"
        app:layout_constraintTop_toTopOf="parent" />

    <!-- 3.身高输入框 -->
    <EditText
        android:id="@+id/heightET"
        android:layout_width="0dp"
        android:layout_height="wrap_content"
        android:layout_marginEnd="32dp"
        android:layout_marginStart="32dp"
        android:ems="10"
        android:inputType="number"
        app:layout_constraintEnd_toEndOf="parent"
        app:layout_constraintStart_toEndOf="@+id/imageView"
        app:layout_constraintTop_toBottomOf="@+id/textView" />

    <!-- 4. "Weight (kg)"提示文字 -->
    <TextView
        android:id="@+id/textView2"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:layout_marginStart="32dp"
        android:layout_marginTop="16dp"
        android:text="@string/bmi_weight"
        android:textSize="20sp"
        app:layout_constraintStart_toEndOf="@+id/imageView"
        app:layout_constraintTop_toBottomOf="@+id/heightET" />

    <!-- 5.体重输入框 -->
    <EditText
        android:id="@+id/weightET"
        android:layout_width="0dp"
        android:layout_height="wrap_content"
        android:layout_marginEnd="32dp"
        android:layout_marginStart="32dp"
        android:ems="10"
        android:inputType="number"
        app:layout_constraintEnd_toEndOf="parent"
        app:layout_constraintStart_toEndOf="@+id/imageView"
        app:layout_constraintTop_toBottomOf="@+id/textView2" />

    <!-- 6. "SEE BMI REPORT NOW" 按钮 -->
    <Button
        android:id="@+id/reportBtn"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:layout_marginStart="32dp"
        android:layout_marginTop="16dp"
        android:text="@string/bmi_btn"
        app:layout_constraintStart_toEndOf="@+id/imageView"
        app:layout_constraintTop_toBottomOf="@+id/weightET" />

    <!-- 7. "About BMI" 按钮 -->
    <Button
        android:id="@+id/aboutBtn"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:layout_marginStart="16dp"
        android:layout_marginTop="16dp"
        android:text="@string/about_button"
        app:layout_constraintStart_toEndOf="@+id/reportBtn"
        app:layout_constraintTop_toBottomOf="@+id/weightET" />
</androidx.constraintlayout.widget.ConstraintLayout>
```

**第3步：新建横屏版报告页 layout-land/activity_report.xml**
这是 PDF 明确要求「学生自己创建」的(第27页)。同样在 `layout-land` 下新建，根元素选 `LinearLayout`。思路是机器人图片在左，BMI 数值和建议文字在右(PDF 第28页的LinearLayout 方案)：

```xml
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:tools="http://schemas.android.com/tools"
    android:id="@+id/main"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:orientation="horizontal"
    android:padding="16dp"
    tools:context=".ReportActivity">

    <!-- 1.体型机器人图片，放左边 -->
    <ImageView
        android:id="@+id/report_image"
        android:layout_width="200dp"
        android:layout_height="200dp"
        android:layout_gravity="center_vertical"
        android:src="@drawable/bot_fit" />

    <!-- 2.右侧竖排：BMI 数值+建议文字 -->
    <LinearLayout
        android:layout_width="0dp"
        android:layout_height="wrap_content"
        android:layout_gravity="center_vertical"
        android:layout_weight="1"
        android:orientation="vertical"
        android:paddingStart="24dp">

        <TextView
            android:id="@+id/report_result"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:paddingTop="10dp"
            android:paddingBottom="10dp"
            android:text="@string/bmi_result"
            android:textSize="20sp" />

        <TextView
            android:id="@+id/report_advice"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:paddingTop="10dp"
            android:paddingBottom="10dp"
            android:text="@string/advice_average"
            android:textSize="20sp" />
    </LinearLayout>

</LinearLayout>
```

注意：横屏版的控件 id (`report_image`、`report_result`、`report_advice`)必须和竖屏版、以及 `ReportActivity.java` 里用到的一模一样，代码才不用改。

#### 功能二：About BMI 按钮(改3个地方)

**第4步：strings.xml 加两句文案**
打开 `res/values/strings.xml`，在 `</resources>` 前加：

```xml
<string name="about_button">About BMI</string>
<string name="about_msg">Body Mass Index (BMI) is a measure of body fat based on height and weight. It is calculated as weight (kg) divided by height (m) squared.</string>
```

(about_msg 这段文字 PDF 里是截图形式，具体措辞你可以按自己课件的截图来改，意思对就行。)

**第5步：竖屏主页 activity_main.xml 加按钮**
打开 `res/layout/activity_main.xml` 在 `reportBtn` 按钮那一段后面、`</ConstraintLayout>` 前面，加上：

```xml
<!-- 7. "About BMI" 按钮 -->
<Button
    android:id="@+id/aboutBtn"
    android:layout_width="wrap_content"
    android:layout_height="wrap_content"
    android:layout_marginStart="16dp"
    android:layout_marginTop="16dp"
    android:text="@string/about_button"
    app:layout_constraintStart_toEndOf="@+id/reportBtn"
    app:layout_constraintTop_toBottomOf="@+id/weightET" />
```

**第6步：MainActivity.java 加弹窗代码**
打开 `MainActivity.java`，做三处改动：

1. 文件顶部 import 区(和其他 import 一起)加两行：
```java
import android.app.AlertDialog;
import android.content.DialogInterface;
```

2. 声明变量(和 `Button submitButton;` 那行一起)：
```java
Button aboutButton;
```

3. 在 `onCreate` 里，找到 `submitButton.setOnClickListener(...)` 那段代码结束之后(大括号闭合后)，加：
```java
// 【Lab03 新增】 About BMI 按钮：点击弹出对话框(对应课件 P30)
aboutButton = (Button) findViewById(R.id.aboutBtn);
aboutButton.setOnClickListener(new View.OnClickListener() {
    @Override
    public void onClick(View v) {
        AlertDialog.Builder builder = new AlertDialog.Builder(MainActivity.this);
        builder.setTitle(R.string.about_button);
        builder.setMessage(R.string.about_msg);
        builder.setPositiveButton("OK", new DialogInterface.OnClickListener() {
            @Override
            public void onClick(DialogInterface dialog, int which) { }
        });
        builder.create();
        builder.show();
    }
});
```

### 做完后怎么验证

1. 点工具栏的绿色 Run 按钮运行。
2. 横屏：把模拟器/手机横过来(模拟器按 Ctrl+F11)，确认主页能看到图标在左、输入框和按钮在右，报告页也完整显示。
3. About 按钮：点「About BMI」，弹出一个标题「About BMI」的对话框，点 OK 能关掉。
4. 原有功能不回归：空输入弹 Toast、正常计算 BMI 和切换机器人图片都还正常。

需要我直接帮你把上面这几处改动写进 `D:/5415project/BMI02` 项目里吗？我可以帮你建好 `layout-land` 文件夹、写好两个横屏布局、改好 `strings.xml`、`activity_main.xml` 和 `MainActivity.java`，你在 Android Studio 里 Sync 一下就能跑。你说一声我就动手。