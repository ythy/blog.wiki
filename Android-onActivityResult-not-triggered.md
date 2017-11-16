`onActivityResult()`  不触发， 原因目前有2点：  
1. 在`AndroidManifest`文件中`activity`设置了 `android:noHistory="true"`  
2. added flag `Intent.FLAG_ACTIVITY_NEW_TASK` while creating intent for startActivityForResult. 

其他可能导致的原因：  
* `android:launchMode="singleInstance"` 配置