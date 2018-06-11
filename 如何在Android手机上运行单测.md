1. 到tools目录下执行编译脚本 选择对应的平台目标和网络类型(可不选)  
cd tools / sh build.sh android googlenet
2. 到scripts目录下，执行push2android.sh，将模型文件及运行单测所需要的二进制文件和paddle-mobile动态库push到手机中，可执行文件在data/local/tmp/bin目录下   
sh scripts/push2android.sh
3. 到手机的data/local/tmp/bin目录下，指定可执行文件寻找动态库的路径  
adb shell  
cd data/local/tmp/bin  
export LD_LIBRARY_PATH=.  
4. 执行单测程序  
./test-googlenet


