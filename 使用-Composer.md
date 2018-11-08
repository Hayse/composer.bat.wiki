现在我们将使用 Composer 来安装项目的依赖。

如果在当前目录下没有一个 **composer.json** 文件，请查看基本用法章节。

要解决和下载依赖，请在项目位置执行 install 命令（CMD模式下）：
```
composer install
```

它将搜索当前目录下存在的 **composer.json** 文件，并按其配置内容下载相关依赖，保存到`vendor`子目录中。

那么，所有依赖信息已处理完毕，在项目中使用只需加入以下PHP语句：
```
require 'vendor/autoload.php';
```

### Composer自我更新

将 Composer 自身升级到最新版本，只需要运行 self-update 命令。它将替换你的 composer.phar 文件到最新版本。

```
php composer.phar self-update
```

### 命令行

为了从命令行获得帮助信息，请运行 composer 或者 composer list 命令，然后结合 --help 命令来获得更多的帮助信息。