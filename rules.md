### formatの実行方法
rootに.clang-formatファイルを作成
```
clang-format -i {file}
```
または
```
find . -name '*.cpp' -or -name '*.hpp' | xargs clang-format -i
```
