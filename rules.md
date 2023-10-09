### formatの実行方法
rootに.clang-formatファイルを作成
```
clang-format -i {file}
```
または
```
find . -name '*.cpp' -or -name '*.hpp' | xargs clang-format -i
```

### googletest
googletest install方法
```
$ git clone https://github.com/google/googletest
$ cd googletest
$ mkdir build
$ cd build
```
sudo 権限がある場合
```
$ cmake ..
$ make install
```
sudo権限がない場合
```
$ cmake .. -DCMAKE_INSTALL_PREFIX=/path/to/your/custom/directory
$ make
$ make install
```

### 静的解析
[clang tidy](https://clang.llvm.org/extra/index.html, "tidy")
[cppcheck](https://cppcheck.sourceforge.io/, "cppcheck")
