## Uiautomator started failed.
### Reason 1:

`app-uiautomator.apk` or `app-uiautomator-test.apk` not installed.

### Reason 2:

`app-uiautomator.apk` and `app-uiautomator-test.apk` signature not match.

The following command is to run uiautomator manually. You will see details about what's is wrong.

```bash
$ adb shell am instrument -w -r -e debug false -e class com.github.uiautomator.stub.Stub \
    com.github.uiautomator.test/android.support.test.runner.AndroidJUnitRunner
```

Normal output is

```bash
INSTRUMENTATION_STATUS: numtests=1
INSTRUMENTATION_STATUS: stream=
com.github.uiautomator.stub.Stub:
INSTRUMENTATION_STATUS: id=AndroidJUnitRunner
INSTRUMENTATION_STATUS: test=testUIAutomatorStub
INSTRUMENTATION_STATUS: class=com.github.uiautomator.stub.Stub
INSTRUMENTATION_STATUS: current=1
INSTRUMENTATION_STATUS_CODE: 1
```

## 出现SSLError
尝试安装下面的依赖
```bash
pip install pyOpenSSL>=0.13
pip install ndg-httpsclient>=0.3.2
```

相关issue：https://github.com/openatx/uiautomator2/issues/49

## 模拟器截图黑屏
原因，minicap不支持模拟器

删除minicap，会自动切换到使用uiautomator中接口截图。
`adb shell rm /data/local/tmp/minicap` 