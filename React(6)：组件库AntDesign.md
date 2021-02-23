### 一、electron
+ 构建桌面应用工具（电脑平板的桌面应用）
### 二、使用
+ `npm install antd`
+ 
```
import {DatePicker} from 'antd'  //按需导入组件
import 'antd/dist/antd.css'   //导入css样式表
ReactDOM.render(<DatePicker></DatePicker>, document.getElementById('app'))
```
+ 一般我们使用的第三方UI组件，他们的样式表文件都是css文件，因此最好不要为.css后缀名的文件启用模块化
+ 推荐自己不要手写.css文件，而是写成scss或less文件，这样为scss或less文件启用模块化
### 三、按需导入配置
见官网