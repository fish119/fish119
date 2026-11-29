title: Windows11切换旧版右键菜单
tags:
  - windows

categories:
  - 小技巧
  
date: 2022-02-01 10:33:18

---

Windows 11 Pro 26300.10075（KB5132057）更新后，原方法失效，更新如下：

<!--more-->

# 切换到旧版右键菜单：

```bash
reg add "HKCU\Software\Classes\CLSID\{86ca1aa0-34aa-4e8b-a509-50c905bae2a2}\InprocServer32" /ve /f & reg add "HKCU\Software\Classes\CLSID\{51668040-5e31-4023-bbe3-149163bd80f1}\InprocServer32" /ve /f

# 重启explorer
taskkill /f /im explorer.exe & start explorer.exe
```

# 恢复回Win11右键菜单：

```bash
reg delete "HKCU\Software\Classes\CLSID\{86ca1aa0-34aa-4e8b-a509-50c905bae2a2}" /f & reg delete "HKCU\Software\Classes\CLSID\{51668040-5e31-4023-bbe3-149163bd80f1}" /f

# 重启explorer
taskkill /f /im explorer.exe & start explorer.exe
```
