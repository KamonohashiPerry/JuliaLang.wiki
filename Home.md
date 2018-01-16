# ダウンロード
[https://julialang.org/downloads/](https://julialang.org/downloads/)

# パスの指定
PATH="/Applications/Julia-0.6.app/Contents/Resources/julia/bin/:${PATH}"  
export PATH

# IJuliaパッケージのインストール
Pkg.add("IJulia")

結構時間がかかる。

# Pythonライブラリのインストール（この例ではscipyを入れたいケース）
using PyCall
pyimport_conda("scipy", "scipy")