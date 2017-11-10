> 根据Android版本不同 分2种方式获取

需要设置权限：  
```
    <uses-permission android:name="android.permission.GET_TASKS"  />
    <uses-permission android:name="android.permission.PACKAGE_USAGE_STATS"
```

### < android 21 

用`getRecentTasks`函数获取

```
        ImageButton ivIcon;
        ActivityManager am = (ActivityManager)getSystemService(ACTIVITY_SERVICE);
        PackageManager pm = this.getPackageManager();
        try {
            List<ActivityManager.RecentTaskInfo> list = am.getRecentTasks(8, 0);
            llTaskBar.removeAllViews();
            for (ActivityManager.RecentTaskInfo ti : list) {
                final Intent intent = ti.baseIntent;
                ResolveInfo resolveInfo = pm.resolveActivity(intent, 0);
                if (resolveInfo != null) {
                    ivIcon = new ImageButton(this);
                    ivIcon.setImageDrawable(resolveInfo.loadIcon(pm));
                    ivIcon.setFocusable(true);
                    ivIcon.setClickable(true);
                    ivIcon.setEnabled(true);
                    ivIcon.setScaleType(ImageView.ScaleType.CENTER);
                    ivIcon.setLayoutParams(new LinearLayout.LayoutParams(dip2px(60), dip2px(60)));
                    ivIcon.setOnClickListener(new View.OnClickListener() {
                        @Override
                        public void onClick(View v) {
                            startActivity(intent);
                            onBack();
                        }
                    });
                    llTaskBar.addView(ivIcon);
                }
            }
        } catch (SecurityException se) {
            se.printStackTrace();
        }
```

### >= android 21  

用 `queryUsageStats` 获取， 需要系统设置， 弹出系统设置的方式：  
```
Intent intent = new Intent(android.provider.Settings.ACTION_USAGE_ACCESS_SETTINGS);
startActivity(intent);
```

代码： 

```
        final long currentTime = System.currentTimeMillis(); // Get current time in milliseconds
        final Calendar cal = Calendar.getInstance();
        cal.add(Calendar.HOUR, -48); // Set year to beginning of desired period.
        final long beginTime = cal.getTimeInMillis(); // Get begin time in milliseconds

        final UsageStatsManager usageStatsManager = (UsageStatsManager) getSystemService(Context.USAGE_STATS_SERVICE);
        final List<UsageStats> queryUsageStats = usageStatsManager.queryUsageStats(UsageStatsManager.INTERVAL_YEARLY, beginTime, currentTime);
        llTaskBar.removeAllViews();
        ImageButton ivIcon;
        for (final UsageStats us : queryUsageStats) {
            final PackageManager pm = this.getPackageManager();
            try {
                PackageInfo pInfo =  pm.getPackageInfo(us.getPackageName(), PackageManager.GET_ACTIVITIES);

                ivIcon = new ImageButton(this);
                ivIcon.setImageDrawable(pm.getApplicationIcon(us.getPackageName()));
                ivIcon.setFocusable(true);
                ivIcon.setClickable(true);
                ivIcon.setEnabled(true);
                ivIcon.setScaleType(ImageView.ScaleType.CENTER);
                ivIcon.setLayoutParams(new LinearLayout.LayoutParams(dip2px(60), dip2px(60)));
                ivIcon.setOnClickListener(new View.OnClickListener() {
                    @Override
                    public void onClick(View v) {
                        Intent intent = pm.getLaunchIntentForPackage(us.getPackageName());
                        if(intent != null){
                            startActivity(intent);
                            onBack();
                        }
                    }
                });
                llTaskBar.addView(ivIcon);
            } catch (PackageManager.NameNotFoundException e) {
                e.printStackTrace();
            }
        }

```