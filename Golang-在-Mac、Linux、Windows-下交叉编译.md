## Golang 支持在一个平台下生成另一个平台可执行程序的交叉编译功能。
### Mac下编译Linux, Windows平台的64位可执行程序：
```
1 CGO_ENABLED=0 GOOS=linux GOARCH=amd64 go build gofile.go
2 CGO_ENABLED=0 GOOS=windows GOARCH=amd64 go build gofile.go
```
### Linux下编译Mac, Windows平台的64位可执行程序：
```
1 CGO_ENABLED=0 GOOS=darwin GOARCH=amd64 go build gofile.go
2 CGO_ENABLED=0 GOOS=windows GOARCH=amd64 go build gofile.go
```

### Windows下编译Mac, Linux平台的64位可执行程序：

```
SET CGO_ENABLED=0
SET GOOS=darwin
SET GOARCH=amd64
go build gofile.go

SET CGO_ENABLED=0
SET GOOS=linux
SET GOARCH=amd64
go build gofile.go
```

 

- GOOS：目标可执行程序运行操作系统，支持 darwin，freebsd，linux，windows
- GOARCH：目标可执行程序操作系统构架，包括 386，amd64，arm

### Golang version 1.5以前版本在首次交叉编译时还需要配置交叉编译环境：
```
1 CGO_ENABLED=0 GOOS=linux GOARCH=amd64 ./make.bash
2 CGO_ENABLED=0 GOOS=windows GOARCH=amd64 ./make.bash
```

- make.bash文件只在Golang源码编译安装情况下才用。

- GOARCH=amd64 GOOS=linux go build -o main main.go

- https://www.cnblogs.com/Youhei/p/6866104.html

- https://studygolang.com/topics/5051