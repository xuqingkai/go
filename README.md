# my.golang

### 创建项目myapp
go mod init myapp

### 安装依赖
go get github.com/labstack/echo/v4

### 运行
当前目录，打开命令行，输入“go.exe”
### 版本支持
1.10是支持XP的最后一个版本，1.20是支持WIN7的最后一个版本

### 设置镜像源，任选一个，使用命令：go env GOPROXY，查看
```
go env -w GOPROXY=https://goproxy.cn,direct

go env -w GOPROXY=https://mirrors.aliyun.com/goproxy,direct
```


