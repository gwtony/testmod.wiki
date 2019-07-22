go mod 使用



Go 在用的版本号协议[semver (Semantic Versioning)](https://semver.org/)。它定义的版本号格式是：

> vMAJOR.MINOR.PATCH

- MAJOR 主版本号，如果有大的版本更新，导致 API 和之前版本不兼容。我们遇到的就是这个问题。

- MINOR 次版本号，当你做了向下兼容的新 feature。

- PATCH 修订版本号，当你做了向下兼容的修复 bug fix。

- v 所有版本号都是 v 开头。

  

- go module的缓存位置：$GOPATH/pkg/mod

### 常用命令

```
go mod init： 生成go.mod
go get -u: 更新依赖包到最新版本
go get -u=patch: 更新依赖包到当前大版本的最新小版本

go get url/to/mod@vx.x.x: 更新依赖包到vx.x.x
go mod vendor： 在项目目录中生成vendor文件夹，把所有依赖库复制过来
go mod verify: 验证module是否存在
go build -mod vendor: 默认编译不用当前vendor目录的lib，这个命令强制使用当前vendor目录下的lib
```

### 升级patch版本

假设lib中没有定义go.mod，只有代码，修改lib后，提交

```
git tag v1.0.1
git push --tags
```

项目通过

```
go get -u=patch
```

就可以升级到这个patch

- 注意这里只能升级patch，如果改动了major和minor版本号，通过这种方式是升级不了的

### 升级major版本

#### 错误的方式

如果lib中没有定义go.mod，此时强行用

```
go get -u
```

也能强制升级到最新major的最新版本，但会看到go.mod中显示以下形式

```
require github.com/gwtony/testmod v2.0.2+incompatible
```

还有一种方式通过指定version tag的方式get，例如：

```
> go get github.com/gwton/testmod@v2.0.3
> cat go.mod
module tmp
go 1.12
require github.com/gwtony/testmod v0.0.0-20190722073634-bf3a14ce6414
```

这时会看到，虽然lib的版本切换到了v2.0.3对应的commit id，但形式不对

#### 正确的方式

正确的方法应该是在lib中创建go.mod，写入新的module信息

```
> cat go.mod
module github.com/gwtony/testmod/v2
```

- 注意，lib中只添加go.mod文件即可，代码不用改动

修改后，需要将调用lib的项目中代码改动下，import lib名与lib的go.mod中保持一致：

```
	- import "github.com/gwtony/testmod"
	+ import "github.com/gwtony/testmod/v2"
```

在项目中执行go get -u后，可以看到v2.0.4已经可以正确找到

```
> cat go.mod
module tmp

go 1.12

require (
	github.com/gwtony/testmod v0.0.0-20190722073634-bf3a14ce6414
	github.com/gwtony/testmod/v2 v2.0.4
)
```

还残留了旧的依赖信息，这里执行go mod tidy，可以看到旧信息被清楚掉

```
> go mod tidy
> cat go.mod
module tmp

go 1.12

require github.com/gwtony/testmod/v2 v2.0.4
```

### 怎样升级minor版本？

TODO