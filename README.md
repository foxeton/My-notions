更换新系统需要删除老的系统文件
总是遇到没有权限，此时可以以此命令来批量处理文件

takeown /f "D:\Windows" /r /d y

icacls "D:\Windows" /grant %username%:F /t

将D:\Windows换成所需要删除的文件目录，并用notepad将这两行代码保存为bat文件
并使用管理员运行，等待处理完毕再进行删除。
