# 第一步：新建工程 (Create a New Project)

1. 打开 Android Studio，选择 New Project -> 模板选择 Empty Activity（注意：新版 Android Studio 请选择 Empty Views Activity，确保能自动生成 XML 布局文件）。
2. 填写工程信息并点击 Finish：
   • Name: BMI
   • Package name: com.example.bmi
   • Language: Java
   • Minimum SDK: API 21: Android 5.0 (Lollipop)
3. 工程创建完成后，系统会自动生成首页文件 `MainActivity.java` 和 `activity_main.xml`

---

# 第二步：准备图片与字符串资源 (Define Resources)

1. 导入图片资源：
   。准备4张图片：`icon_128.png` (应用图标)、`bot_fat.png` (偏胖图标)、`bot_fit.png` (正常图标)、`bot_thin.png` (偏瘦图标)（文件名必须全小写）。
   。复制这4张图片，在 Android Studio 左侧项目树中展开 `app -> res`，右键点击 `drawable` 文件夹选择 Paste 粘贴进去。

2. 配置文字常量 (`strings.xml`)：
   。打开 `app -> res -> values -> strings.xml`，将内容替换为以下代码（集中管理界面文字，方便后续调用）：
   ```xml
   <resources>
       <string name="app_name">BMI</string>
       <string name="bmi_height">Height (cm)</string>
       <string name="bmi_weight">Weight (kg)</string>
       <string name="bmi_btn">See BMI Report Now</string>
       <string name="bmi_result">Your BMI value is</string>
       <string name="bmi_warning">Height/Weight cannot be empty.</string>
       <string name="advice_light">You need more calories!</string>
       <string name="advice_average">You look great!</string>
       <string name="advice_heavy">You should be on diet!</string>
       <string name="menu_settings">Settings</string>
   </resources>
   ```

---

# 第三步：编写首页（输入身高体重）

1. 设计首页界面 (`activity_main.xml`)：
   。打开 `app -> res -> layout -> activity_main.xml`，切换到右上角的 Code 视图，填入以下约束布局 (ConstraintLayout) 代码：
   ```xml
   <?xml version="1.0" encoding="utf-8"?>
   <androidx.constraintlayout.widget.ConstraintLayout xmlns:android="http://schemas.android.com/apk/res/android"
       xmlns:app="http://schemas.android.com/apk/res-auto"
       xmlns:tools="http://schemas.android.com/tools"
       android:layout_width="match_parent"
       android:layout_height="match_parent"
       tools:context=".MainActivity">

       <ImageView
           android:id="@+id/imageView"
           android:layout_width="140dp"
           android:layout_height="140dp"
           android:layout_marginStart="8dp"
           android:layout_marginTop="16dp"
           android:layout_marginEnd="8dp"
           app:layout_constraintEnd_toEndOf="parent"
           app:layout_constraintStart_toStartOf="parent"
           app:layout_constraintTop_toTopOf="parent"
           app:srcCompat="@drawable/icon_128" />

       <TextView
           android:id="@+id/textView"
           android:layout_width="wrap_content"
           android:layout_height="wrap_content"
           android:layout_marginStart="16dp"
           android:layout_marginTop="16dp"
           android:text="@string/bmi_height"
           android:textSize="20sp"
           app:layout_constraintStart_toStartOf="parent"
           app:layout_constraintTop_toBottomOf="@+id/imageView" />

       <EditText
           android:id="@+id/heightET"
           android:layout_width="0dp"
           android:layout_height="wrap_content"
           android:layout_marginStart="16dp"
           android:layout_marginEnd="8dp"
           android:ems="10"
           android:inputType="numberDecimal"
           app:layout_constraintEnd_toEndOf="parent"
           app:layout_constraintStart_toStartOf="parent"
           app:layout_constraintTop_toBottomOf="@+id/textView" />

       <TextView
           android:id="@+id/textView2"
           android:layout_width="wrap_content"
           android:layout_height="wrap_content"
           android:layout_marginStart="16dp"
           android:layout_marginTop="8dp"
           android:text="@string/bmi_weight"
           android:textSize="20sp"
           app:layout_constraintStart_toStartOf="parent"
           app:layout_constraintTop_toBottomOf="@+id/heightET" />

       <EditText
           android:id="@+id/weightET"
           android:layout_width="0dp"
           android:layout_height="wrap_content"
           android:layout_marginStart="16dp"
           android:layout_marginEnd="8dp"
           android:ems="10"
           android:inputType="numberDecimal"
           app:layout_constraintEnd_toEndOf="parent"
           app:layout_constraintStart_toStartOf="parent"
           app:layout_constraintTop_toBottomOf="@+id/textView2" />

       <Button
           android:id="@+id/reportBtn"
           android:layout_width="wrap_content"
           android:layout_height="wrap_content"
           android:layout_marginStart="16dp"
           android:layout_marginTop="16dp"
           android:text="@string/bmi_btn"
           app:layout_constraintStart_toStartOf="parent"
           app:layout_constraintTop_toBottomOf="@+id/weightET" />
   </androidx.constraintlayout.widget.ConstraintLayout>
   ```

2. 编写首页逻辑 (`MainActivity.java`)：
   。打开 `app -> java -> com.example.bmi -> MainActivity.java`
   。此处直接整合了课件后面的输入非空校验（防止空白输入导致闪退）和 SharedPreferences 数据持久化（自动记忆上次输入的身高体重）功能：
   ```java
   package com.example.bmi;

   import android.content.Intent;
   import android.content.SharedPreferences;
   import android.os.Bundle;
   import android.view.View;
   import android.widget.Button;
   import android.widget.EditText;
   import android.widget.Toast;
   import androidx.appcompat.app.AppCompatActivity;

   public class MainActivity extends AppCompatActivity {

       EditText vHeight, vWeight;
       Button submitButton;

       @Override
       protected void onCreate(Bundle savedInstanceState) {
           super.onCreate(savedInstanceState);
           setContentView(R.layout.activity_main);

           // 绑定界面控件
           vHeight = findViewById(R.id.heightET);
           vWeight = findViewById(R.id.weightET);
           submitButton = findViewById(R.id.reportBtn);

           // 按钮点击监听
           submitButton.setOnClickListener(new View.OnClickListener() {
               @Override
               public void onClick(View v) {
                   String height = vHeight.getText().toString();
                   String weight = vWeight.getText().toString();

                   // 校验输入是否为空
                   if (height.equals("") || weight.equals("")) {
                       Toast.makeText(MainActivity.this, R.string.bmi_warning, Toast.LENGTH_LONG).show();
                   } else {
                       // 保存当前输入的数据
                       savePreferences(height, weight);

                       // 使用显式 Intent 打包数据并跳转到 ReportActivity
                       Intent intent = new Intent(getApplicationContext(), ReportActivity.class);
                       Bundle bundle = new Bundle();
                       bundle.putString("height", height);
                       bundle.putString("weight", weight);
                       intent.putExtras(bundle);
                       startActivity(intent);
                   }
               }
           });
       }

       // 保存数据到本地
       public void savePreferences(String h, String w) {
           SharedPreferences pref = getSharedPreferences("BMI", MODE_PRIVATE);
           pref.edit().putString("height", h).apply();
           pref.edit().putString("weight", w).apply();
       }

       // 读取本地保存的数据
       public void loadPreferences() {
           SharedPreferences pref = getSharedPreferences("BMI", MODE_PRIVATE);
           vHeight.setText(pref.getString("height", "0"));
           vWeight.setText(pref.getString("weight", "0"));
       }

       // 每次页面启动时自动填充历史数据
       @Override
       protected void onStart() {
           super.onStart();
           loadPreferences();
       }
   }
   ```

---

# 第四步：新建并编写结果报告页 (ReportActivity)

1. 创建第二个页面：
   。右键点击 `app -> java -> com.example.bmi` 文件夹，选择 New -> Activity -> Empty Views Activity（或 Empty Activity）。
   。将 Activity Name 命名为 `ReportActivity`，Layout Name 保持 `activity_report`，点击 Finish。

2. 设计结果页界面 (`activity_report.xml`)：
   。打开 `app -> res -> layout -> activity_report.xml`，切换到 Code 视图，填入以下线性布局 (LinearLayout) 代码：
   ```xml
   <?xml version="1.0" encoding="utf-8"?>
   <LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
       android:layout_width="match_parent"
       android:layout_height="match_parent"
       android:orientation="vertical"
       android:padding="16dp">

       <ImageView
           android:id="@+id/report_image"
           android:layout_width="240dp"
           android:layout_height="240dp"
           android:layout_gravity="center_horizontal"
           android:paddingTop="40dp"
           android:paddingBottom="10dp"
           android:src="@drawable/bot_fit" />

       <TextView
           android:id="@+id/report_result"
           android:layout_width="wrap_content"
           android:layout_height="wrap_content"
           android:layout_gravity="center_horizontal"
           android:paddingTop="10dp"
           android:paddingBottom="10dp"
           android:text="@string/bmi_result"
           android:textSize="20sp" />

       <TextView
           android:id="@+id/report_advice"
           android:layout_width="wrap_content"
           android:layout_height="wrap_content"
           android:layout_gravity="center_horizontal"
           android:paddingTop="10dp"
           android:paddingBottom="10dp"
           android:text="@string/advice_average"
           android:textSize="20sp" />
   </LinearLayout>
   ```

3. 编写计算与判断逻辑 (`ReportActivity.java`)：
   。打开 `ReportActivity.java`，粘贴以下代码（根据公式 $\text{BMI} = \frac{\text{体重(kg)}}{\text{身高(m)}^2}$ 计算并切换对应的状态图和提示语）：
   ```java
   package com.example.bmi;

   import android.os.Bundle;
   import android.widget.ImageView;
   import android.widget.TextView;
   import androidx.appcompat.app.AppCompatActivity;
   import java.text.DecimalFormat;

   public class ReportActivity extends AppCompatActivity {

       @Override
       public void onCreate(Bundle savedInstanceState) {
           super.onCreate(savedInstanceState);
           setContentView(R.layout.activity_report);

           // 接收 MainActivity 传来的身高和体重数据
           Bundle bundle = getIntent().getExtras();
           double height = Double.parseDouble(bundle.getString("height")) / 100;
           double weight = Double.parseDouble(bundle.getString("weight"));
           double bmi = weight / (height * height);

           // 格式化为保留两位小数并显示
           DecimalFormat nf = new DecimalFormat("0.00");
           TextView result = findViewById(R.id.report_result);
           result.setText("Your BMI value is " + nf.format(bmi));

           // 根据 BMI 区间显示对应的机器人图片和健康建议
           ImageView image = findViewById(R.id.report_image);
           TextView advice = findViewById(R.id.report_advice);

           if (bmi > 25) {
               image.setImageResource(R.drawable.bot_fat);
               advice.setText(R.string.advice_heavy);
           } else if (bmi < 20) {
               image.setImageResource(R.drawable.bot_thin);
               advice.setText(R.string.advice_light);
           } else {
               image.setImageResource(R.drawable.bot_fit);
               advice.setText(R.string.advice_average);
           }
       }
   }
   ```

---

# 第五步：检查清单文件与更换 App 图标 (AndroidManifest.xml)

打开 `app -> manifests -> AndroidManifest.xml`，确保两个 Activity 都已注册，并将桌面图标修改为星星图标 `@drawable/icon_128`：
```xml
<application
    android:allowBackup="true"
    android:icon="@drawable/icon_128"
    android:label="@string/app_name"
    android:roundIcon="@drawable/icon_128"
    android:supportsRtl="true"
    android:theme="@style/Theme.BMI">
    <activity
        android:name=".MainActivity"
        android:exported="true">
        <intent-filter>
            <action android:name="android.intent.action.MAIN" />
            <category android:name="android.intent.category.LAUNCHER" />
        </intent-filter>
    </activity>
    <activity android:name=".ReportActivity" />
</application>
```
（注：如果原有 `<application>` 标签中的 `android:theme` 是项目默认生成的名称，保留你项目原本的 `android:theme` 即可，只修改 `icon`、`roundIcon` 和确认 `<activity>` 标签）。

---

# 第六步：运行与真机调试

1. 模拟器运行：点击 Android Studio 顶部工具栏绿色的 Run 'app'（三角形运行按钮），等待编译完成即可在模拟器中测试。
2. 真机运行：
   。打开手机设置 -> 关于手机，连续点击版本号 (Build Number) 7次开启开发者模式。
   。返回设置 -> 开发者选项，打开 USB调试 (USB Debugging)。
   。用数据线连接电脑，手机弹窗点击“允许USB调试”，顶部设备栏选中你的手机型号后点击运行按钮，即可将 `.apk` 安装到真机上。