###  重点
1. 需要root
2. adb shell 指令

### 指令
点击指令： `input tap x y`  

### 代码
```
private void execShellCmd(String cmd) {
	try {
		Process process = Runtime.getRuntime().exec("su");
		OutputStream outputStream = process.getOutputStream();
		DataOutputStream dataOutputStream = new DataOutputStream(
				outputStream);
		dataOutputStream.writeBytes(cmd);
		dataOutputStream.flush();
		dataOutputStream.close();
		outputStream.close();
	} catch (Throwable t) {
		t.printStackTrace();
	}
}

execShellCmd("input tap 40 100");

```

### 要点
1. 获取点击坐标时 `event.getRawX()` 坐标是不包括手机顶部状态栏的， 所以计算 `input tap` 坐标时，  
  Y 值要加上状态栏高度。