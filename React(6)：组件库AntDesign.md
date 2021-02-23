### 一、electron
+ 构建桌面应用工具（电脑平板的桌面应用）
### 二、使用
+ `npm install antd`
+ 
```
import {DatePicker} from 'antd'  //按需导入组件
import 'antd/dist/antd.css'   //导入css样式表
ReactDOM.render(<DatePicker/>, document.getElementById('app'))
```
+ 一般我们使用的第三方UI组件，他们的样式表文件都是css文件，因此最好不要为.css后缀名的文件启用模块化
+ 推荐自己不要手写.css文件，而是写成scss或less文件，这样为scss或less文件启用模块化
### 三、按需导入配置
+ 虽然我们只用到了DatePicker组件的样式表，但是该方法却全局引入了所有AntDesign组件的样式表。这样做的结果就是将来会打包大量没用的代码。因此我们需要真正地实现按需导入AntDesign组件，只导入与我们用到的组件相对应的样式表，有两种解决方案：
    - 手动引入：
    ```
    导入组件：import {DatePicker} from "antd"
    导入该组件对应的css文件：import "antd/lib/date-picker/style/css"
    ```
    - 使用babel-plugin-import（推荐）
        * 装包：npm i babel-plugin-import
        * 配置.babelrc文件：在plugins节点下新增规则["import", {"libraryName": "antd", "style": "css"}]
          ```
          plugins: [
              ...,
              ["import", {"libraryName": "antd", "style": "css"}]
          ]
          ```
        * 然后只需从antd引入模块即可，无需单独引入样式，等同于手动引入的方式  
          `import {DatePicker} from "antd"`