##gulp
###安装node npm 
可以用淘宝的镜像 cnpm
###安装gulp
`npm install -g gulp`

`npm install--save-dev gulp`

安装完成以后，可以用gulp -v试一试是否正确

[20:29:16] CLI version 3.8.5
[20:29:16] Local version 3.8.5

###package.json文件
`npm init` 初始化

###新建 gulpfile.js 文件
可直接copy一个配置文件

###gulp几个重要命令
`gulp.task(name, fn)`这个你应经见过了

`gulp.run(tasks...)`尽可能多的并行运行多个task

`gulp.watch(glob, fn)`当glob内容发生改变时，执行fn

`gulp.src(glob)`返回一个可读的stream

`gulp.dest(glob)`返回一个可写的stream