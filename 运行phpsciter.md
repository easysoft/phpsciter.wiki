# PHPSciter

PHPSciter的对象,通过这个类，我们可以实现PHPSciter和sciter-sdk(https://github.com/sciter-sdk/go-sciter)之间进行交互

## 版本支持情况

尽量使用php7的版本

## 使用事例

```php
<?php

$oSciter = new PHPSciter();
$oSciter->setResourcePath('file://' . __DIR__ . '/res/');
$oSciter->setWindowFrame(100, 100, 100 + 500 + 1, 100 + 500 + 1);
$oSciter->setWindowTitle('hello');
$oSciter->loadFile('index.php');

$oSciter->setOption(PHPSciter::SCITER_SET_SCRIPT_RUNTIME_FEATURES,
PHPSciter::ALLOW_FILE_IO | PHPSciter::ALLOW_SOCKET_IO | PHPSciter::ALLOW_EVAL |
                               PHPSciter::ALLOW_SYSINFO);


$oSciter->run(PHPSciter::SW_TITLEBAR | PHPSciter::SW_RESIZEABLE | PHPSciter::SW_MAIN | PHPSciter::SW_ENABLE_DEBUG
|PHPSciter::SW_CONTROLS);
?>
```

### __construct()
创建一个PHPSciter对象

构造方法。

```php
PHPSciter::__construct();
```

### setResourcePath

设置PHPSciter的资源路径

```php
PHPSciter->setResourcePath('file://' . __DIR__ . '/res/')
```

* **参数**
  * **`string $path`**
     * **功能**：PHPSciter资源的加载路径

### setWindowFrame

设置PHPSciter的模态对话框的上、下、左、右的高度
```php
PHPSciter->setWindowFrame(100, 100, 100 + 500 + 1, 100 + 500 + 1)
```

* **参数**
  * **`int $left`**
     * **功能**：设置模态对话框左边的长度
  * **`int $right`**
     * **功能**：设置模态对话框右边的长度
  * **`int $top`**
     * **功能**：设置模态对话框上边的长度
  * **`int $bottom`**
     * **功能**：设置模态对话框底部的长度

### setWindowTitle

设置PHPSciter的模态对话框的标题

```php
PHPSciter->setWindowTitle("hello")
```

* **参数**
  * **`int $title`**
     * **功能**：设置模态对话框的标题

### loadFile
设置PHPSciter的模态对话框的标题

```php
PHPSciter->loadFile("index.php")
```

* **参数**
  * **`int $file`**
     * **功能**：设置setResourcePath资源路径下要加载的文件名字，即入口文件位置

### setOption
设置PHPSciter的选项

```php
PHPSciter->setOption(PHPSciter::SCITER_SET_SCRIPT_RUNTIME_FEATURES, PHPSciter::ALLOW_FILE_IO | PHPSciter::ALLOW_SOCKET_IO | PHPSciter::ALLOW_EVAL | PHPSciter::ALLOW_SYSINFO)
```

* **参数**
  * **`int $option`**
     * **功能**：设置PHPSciter的选项名称
  * **`int $option_value`**
     * **功能**：设置PHPSciter的选项值

```
PHPSCITER_SMOOTH_SCROLL
PHPSCITER_CONNECTION_TIMEOUT
PHPSCITER_HTTPS_ERROR
PHPSCITER_FONT_SMOOTHING
PHPSCITER_TRANSPARENT_WINDOW
PHPSCITER_SET_GPU_BLACKLIST
PHPSCITER_SET_SCRIPT_RUNTIME_FEATURES
PHPSCITER_SET_GFX_LAYER
PHPSCITER_SET_DEBUG_MODE
PHPSCITER_SET_UX_THEMING
PHPSCITER_ALPHA_WINDOW
PHPSCITER_SET_INIT_SCRIPT
PHPSCITER_SET_MAIN_WINDOW
PHPSCITER_SET_MAX_HTTP_DATA_LENGTH
```