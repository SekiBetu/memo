
> ~\portable_config\mpv.conf

```ini
save-position-on-quit=no  # 不保存退出时的播放器位置
# save-watch-history=no  # 不保存观看历史(已失效，现被recentmenu接管)
```

> ~\portable_config\scripts\ontop_mode.lua

```lua
 mp.add_timeout(0.5, function()
     local saved = load_state()
     if saved then index = saved end
     initial_load_done = true
     apply()
-    show_feedback(i18n.t('置顶模式：') .. current().label)  -- 删除后打开视频时不显示置顶模式提示
 end)
```

> ~\portable_config\scripts\simplehistory.lua

```lua
function history_incognito_mode()
  if not incognito_mode then
    incognito_mode = true
    mp.set_property_native('user-data/simplehistory/incognito', incognito_mode)
-   if o.osd_messages == true then
+   if o.osd_messages == true and (not o.auto_run_incognito_mode or incognito_auto_run_triggered) then  -- 修改后打开视频时不显示无痕历史已开启
      log_osd_message('无痕历史已开启\n本次播放不会写入历史记录')
    end
    log_info('无痕历史已开启')
```

> ~\portable_config\script-opts\autoload.conf

```ini
disabled=yes  # 不自动加载同目录文件(提升打开速度)
```

> ~\portable_config\script-opts\recentmenu.conf

```ini
enabled=no  # 不保存最近观看
```

> ~\portable_config\script-opts\simplehistory.conf

```ini
auto_run_incognito_mode=yes  # 自动运行隐身模式(不保存观看进度)
```
