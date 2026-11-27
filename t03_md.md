# 第1步：中文/英文切换

原理：`res/values/strings.xml` 放英文（默认），`res/values-zh/strings.xml` 放中文，系统语言是中文就自动用中文，代码里不用写 `if`。

## 1.1 新建中文资源目录

`app/src/main/res` 右键 → New → Android Resource Directory 命名 `values-zh`：选择 locale

- Resource type: `values`
- Source set: `main`
- Available qualifiers 里选 Language，输入 `zh`
- 目录名会自动变成 `values-zh` OK

在 `values-zh` 上右键 New → Values Resource File，文件名 `strings`，粘贴：

```xml
<resources>
    <string name="app_name">BMI</string>
    <string name="bmi_height">高度(cm)</string>
    <string name="bmi_weight">重量(kg)</string>
    <string name="bmi_btn">看你的BMI报告</string>
    <string name="bmi_result">你的BMI指数是</string>
    <string name="bmi_warning">身高/体重不能为空。</string>
    <string name="advice_light">你需要更多卡路里!</string>
    <string name="advice_average">你的体重非常好!</string>
    <string name="advice_heavy">你该注意饮食了!</string>
    <string name="about_button">关于BMI</string>
    <string name="about_msg">BMI = 身体质量指数 = 体重(kg) / 身高(m)的平方。BMI在20至25 之间表示体重理想。</string>
    <string name="menu_about">关于BMI</string>
    <string name="menu_wiki">BMI 维基</string>
    <string name="menu_exit">离开</string>
    <string name="menu_language">语言</string>
    <string name="ok">确定</string>
</resources>
```

英文 `values/strings.xml` 末尾补上这5条：

```xml
<string name="menu_about">About BMI</string>
<string name="menu_wiki">BMI Wiki</string>
<string name="menu_exit">Exit</string>
<string name="menu_language">Language</string>
<string name="ok">OK</string>
```

## 1.2 去掉代码里写死的文字

`MainActivity.java` 里的：

```java
builder.setPositiveButton("OK", new DialogInterface.OnClickListener() { ... });
```

改成：

```java
builder.setPositiveButton(R.string.ok, null);
```

（第2步会把这段整体换成 `showAboutDialog()`，这里先知道“用户能看到的字不能写死”就行。）

## 1.3 验证

模拟器 Settings → System → Languages & input → Languages → Add a language → 中文(简体)，拖到第一位。回 app 逐项检查：两个标签、按钮、About 对话框、报告页、空输入 Toast，全中文才算过；再切回 English 检查一遍。

## 1.4（可选加分）App 内自己切语言

1. 新建 `res/xml/locales_config.xml`：

```xml
<?xml version="1.0" encoding="utf-8"?>
<locale-config xmlns:android="http://schemas.android.com/apk/res/android">
    <locale android:name="en" />
    <locale android:name="zh-CN" />
</locale-config>
```

2. `AndroidManifest.xml` 的 `<application>` 标签里加：

```xml
android:localeConfig="@xml/locales_config"
```

3. 第2步的菜单里保留“语言”子菜单，点击时调用：

```java
AppCompatDelegate.setApplicationLocales(LocaleListCompat.forLanguageTags("zh-CN"));
```

`"en"` 换英文。它会自动重建 Activity。如果杀掉 app 再打开语言又变回去，再加：

```xml
<meta-data android:name="autoStoreLocales" android:value="true" />
```

不做这一步也能交作业（课件标准做法就是跟随系统语言）。

---

# 第2步：Toolbar + 选项菜单 + 上下文菜单

## 2.1 先确认主题是 NoActionBar

打开 `res/values/themes.xml`，应该是：

```xml
<style name="Base.Theme.BMI01" parent="Theme.Material3.DayNight.NoActionBar">
```

`res/values-night/themes.xml` 里那一行也必须是 `.NoActionBar`

这两个文件不要改成 `Theme.Material3.DayNight`，否则系统会再给你一条 ActionBar，屏幕上会出现两条标题栏，而且又回到遮挡问题。

## 2.2 竖屏布局加 Toolbar

`res/layout/activity_main.xml`，三处改动：

第一处，根标签里 `android:layout_height="match_parent"` 下面加一行：

```xml
android:fitsSystemWindows="true"
```

第二处，根标签 `>` 之后、`<ImageView>` 之前插入：

```xml
<com.google.android.material.appbar.MaterialToolbar
    android:id="@+id/toolbar"
    android:layout_width="0dp"
    android:layout_height="?attr/actionBarSize"
    android:background="?attr/colorSurface"
    app:title="@string/app_name"
    app:layout_constraintEnd_toEndOf="parent"
    app:layout_constraintStart_toStartOf="parent"
    app:layout_constraintTop_toTopOf="parent" />
```

第三处，ImageView 里：

```xml
改前：app:layout_constraintTop_toTopOf="parent"
改后：app:layout_constraintTop_toBottomOf="@+id/toolbar"
```

顺手把图标改成自适应尺寸（这一步同时算在“多屏支持”里）：

```xml
android:layout_width="0dp"
android:layout_height="0dp"
app:layout_constraintDimensionRatio="1:1"
app:layout_constraintWidth_percent="0.36"
```

## 2.3 横屏布局同样处理

`res/layout-land/activity_main.xml`：

- 根标签加 `android:fitsSystemWindows="true"`
- 插入和上面一模一样的 MaterialToolbar（id 也必须是 `toolbar`）
- ImageView：`layout_constraintTop_toTopOf="parent"` → `layout_constraintTop_toBottomOf="@+id/toolbar"`（保留 `bottom_toBottomOf="parent"`，让它在剩余空间垂直居中）
- 第一个 TextView：`marginTop="72dp"` → `8dp`，`constraintTop_toTopOf="parent"` → `toBottomOf="@+id/toolbar"`
- 第二个 TextView：`marginTop="12dp"` → `8dp`
- `reportBtn`: `marginTop="40dp"` → `16dp`
- `aboutBtn` 改成放在报告按钮下方，否则横屏会挤出屏幕：

```xml
改前：
app:layout_constraintStart_toEndOf="@+id/reportBtn"
app:layout_constraintTop_toBottomOf="@+id/weightET"

改后：
app:layout_constraintStart_toStartOf="@+id/reportBtn"
app:layout_constraintTop_toBottomOf="@+id/reportBtn"
android:layout_marginStart="32dp"
android:layout_marginTop="8dp"
```

## 2.4 建选项菜单

`res` 右键 → New → Android Resource Directory → Resource type 选 `menu` → OK。

在 `menu` 上右键 → New → Menu Resource File → 文件名 `menu_options`：

```xml
<?xml version="1.0" encoding="utf-8"?>
<menu xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto">

    <item
        android:id="@+id/menu_about"
        android:title="@string/menu_about"
        app:showAsAction="always" />

    <item
        android:id="@+id/menu_wiki"
        android:title="@string/menu_wiki"
        app:showAsAction="never" />

    <item
        android:id="@+id/menu_exit"
        android:title="@string/menu_exit"
        app:showAsAction="never" />

    <!-- 没做 1.4 就删掉这一整块 -->
    <item
        android:id="@+id/menu_language"
        android:title="@string/menu_language"
        app:showAsAction="never">
        <menu>
            <item android:id="@+id/menu_lang_en" android:title="English" />
            <item android:id="@+id/menu_lang_zh" android:title="中文" />
        </menu>
    </item>
</menu>
```

`always` 会直接显示在 Toolbar 右侧（对应课件的 ABOUT BMI）；`never` 收进右侧 `⋮`。

## 2.5 建上下文菜单

同样方式新建 `menu_context.xml`：

```xml
<?xml version="1.0" encoding="utf-8"?>
<menu xmlns:android="http://schemas.android.com/apk/res/android">
    <item android:id="@+id/menu_ctx_about" android:title="@string/menu_about" />
    <item android:id="@+id/menu_ctx_wiki" android:title="@string/menu_wiki" />
</menu>
```

## 2.6 MainActivity 接线

a. `onCreate()` 里 `setContentView(...)` 的下一行加：

```java
setSupportActionBar(findViewById(R.id.toolbar));
```

b. `registerForContextMenu(findViewById(R.id.imageView));` 放在 `onCreate()` 末尾（aboutButton 监听之后）。

c. 把 About 按钮的监听简化成：

```java
aboutButton.setOnClickListener(v -> showAboutDialog());
```

d. 在类里、最后一个 `}` 之前追加：

```java
@Override
public boolean onCreateOptionsMenu(Menu menu) {
    getMenuInflater().inflate(R.menu.menu_options, menu);
    return true;
}

@Override
public boolean onOptionsItemSelected(MenuItem item) {
    int id = item.getItemId();
    if (id == R.id.menu_about) { showAboutDialog(); return true; }
    if (id == R.id.menu_wiki) { openWiki(); return true; }
    if (id == R.id.menu_exit) { finish(); return true; }
    if (id == R.id.menu_lang_en) { switchLanguage("en"); return true; }
    if (id == R.id.menu_lang_zh) { switchLanguage("zh-CN"); return true; }
    return super.onOptionsItemSelected(item);
}

@Override
public void onCreateContextMenu(ContextMenu menu, View v, ContextMenu.ContextMenuInfo info) {
    super.onCreateContextMenu(menu, v, info);
    getMenuInflater().inflate(R.menu.menu_context, menu);
}

@Override
public boolean onContextItemSelected(MenuItem item) {
    int id = item.getItemId();
    if (id == R.id.menu_ctx_about) { showAboutDialog(); return true; }
    if (id == R.id.menu_ctx_wiki) { openWiki(); return true; }
    return super.onContextItemSelected(item);
}

private void showAboutDialog() {
    new AlertDialog.Builder(this)
        .setTitle(R.string.about_button)
        .setMessage(R.string.about_msg)
        .setPositiveButton(R.string.ok, null)
        .show();
}

private void openWiki() {
    startActivity(new Intent(Intent.ACTION_VIEW,
        Uri.parse("https://en.wikipedia.org/wiki/Body_mass_index")));
}

private void switchLanguage(String tag) {
    AppCompatDelegate.setApplicationLocales(LocaleListCompat.forLanguageTags(tag));
}
```

e. import 补上（Alt+Enter 也能自动加）：

```java
import android.view.Menu;
import android.view.MenuItem;
import android.view.ContextMenu;
import android.net.Uri;
import androidx.appcompat.app.AppCompatDelegate;
import androidx.core.os.LocaleListCompat;
```

## 2.7 验证

- 顶部一条白色 Toolbar：左边“BMI”，右边“ABOUT BMI” + `⋮`
- 图标完整，Toolbar 下沿到图标之间有明显间距
- 点 `⋮`：BMI Wiki / Exit (+ Language)
- 长按星星：浮动“About BMI / BMI Wiki”
- 点 Wiki 打开浏览器；点 Exit 退出
- 切系统语言到中文：Toolbar 右侧变“关于BMI”，三点里是“BMI 维基/离开”
- 转横屏：Toolbar 仍在顶部，图标和按钮不被压

## 2.8 四个常见坑

1. 出现两条标题栏：主题还是 `Theme.Material3.DayNight`（带 ActionBar），改回 `.NoActionBar`
2. Toolbar 顶到状态栏、和时间重叠：根布局漏了 `android:fitsSystemWindows="true"`
3. 菜单不出来：Toolbar 的 id 不是 `toolbar`，或漏了 `setSupportActionBar`
4. 长按没反应：`R.id.imageView` 与布局 id 不一致（横屏也要同名）

---

# 第3步：多种显示模式

判断标准：宽高用 dp、文字用 sp、能用 `wrap_content` / `0dp` + 约束就别写死数字。

## 3.1 竖屏

- 图标已经在 2.2 改成 `0dp` + 百分比 + 1:1，不用再动
- 按钮如果还是 `212dp × 61dp`，改成 `wrap_content`，用 `paddingStart/End="24dp"`、`paddingTop/Bottom="12dp"` 撑开
- 标签 `25sp` 可以保留

## 3.2 横屏

`layout-land/activity_report.xml` 里有一行 `android:layout_marginEnd="531dp"`，这是按某台设备写死的，删掉，否则换屏幕图片就被挤偏。

## 3.3 图标多密度（课件明确要求）

File → New → Image Asset → 选图片 → 一路 Next/Finish，会生成 `mipmap-mdpi` 到 `mipmap-xxxhdpi` 五套。

然后 `AndroidManifest.xml` 改成：

```xml
android:icon="@mipmap/ic_launcher"
android:roundIcon="@mipmap/ic_launcher_round"
```

现在用的是 `@drawable/icon_128`（单张图），高分屏会糊，这一项容易丢分。

## 3.4 平板（可选加分）

新建 `res/layout-sw600dp/`，把竖屏 `activity_main.xml` 复制进去，图标改 `240dp`、字号 `28sp`。平板会自动用这个布局。

## 3.5 测试

Device Manager 建三个：普通手机（Pixel 5）、平板（Pixel Tablet）、小屏（4.7寸）。每个跑一次 + 旋转横屏。布局编辑器右上角还有 Layout Validation，能一次预览多种尺寸。

## 3.6 深色模式

`values-night/themes.xml` 已有，`DayNight` 主题会自动跟系统变。只要保证 2.1 里两个 themes 都是 `.NoActionBar`，深色下 Toolbar 和菜单不会消失。

---

# 第4步：提交前自检

按这个顺序做，每步跑一次并截图：语言（约30分钟）→ Toolbar 和菜单（约1.5小时）→ 多屏（约1小时）。

截图清单：
1. 英文主页（竖屏）
2. 中文主页（竖屏）
3. 中文 About 对话框
4. 英文报告页 / 中文报告页
5. Toolbar 上 “ABOUT BMI” + 展开的三点（英文）
6. 中文三点菜单（关于BMI / BMI 维基 / 离开）
7. 长按星星的上下文菜单（英、中各一张）
8. 横屏主页
9. 平板主页
10. 新的启动图标

全部改完再跑一次 Release 构建（Build → Generate Signed Bundle/APK 或直接 Build → Build APK），确认没有报错再交。