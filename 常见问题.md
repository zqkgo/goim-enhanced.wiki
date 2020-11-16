## 编译proto文件

* proto文件的编译使用了[gogo的插件](https://github.com/gogo/protobuf)，使用前需先安装，参考[这里](https://github.com/gogo/protobuf#more-speed-and-more-generated-code)。
* proto文件中的import依赖$GOPATH，所以确保被依赖的文件存在，并且在protoc的参数中指定查找路径