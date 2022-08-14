# 添加自定义文档

本项目已经附带了几个文档的demo，它们在项目的 `server/projects` 目录下面，每一个文件夹下都对应一个文档。

所以如果需要添加一个新项目，就需要在这个目录下创建一个新文件夹。

### 创建config.yml文件

接下来需要在目录下创建一个 `config.yml` 文件，用来描述文档信息，例如

```yaml
title: XXXX 中文文档
docURL: https://www.example.com/docs/
# 需要注入的本地css文件
styles:
  - css/style1.css
  - css/style2.css
```

这个时候，web界面就能看到这个文档项目。

![Snipaste_2022-08-14_15-33-08](images/Snipaste_2022-08-14_15-33-08.png)

### 创建fetch.js文件

`fetch.js` 是需要在浏览器中(目标文档页)执行的脚本代码，用于抓取文档信息，并发送给后端接口保存。通常一个文档都会有一个树状的链接目录，在`fetch.js`代码中对应一个菜单项**列表**(menuList)。

```typescript
// 每个菜单项的typescript类型描述如下
export interface MenuInfo {
    title: string,//链接文本
    url: string,//链接地址
    children: MenuInfo[]//子菜单项
}
```

如下是一个菜单项**列表**(MenuInfo[])的数据结构示例

```json
[
	{
		"title": "简介",
		"url": "https://go-kratos.dev/docs/category/%E7%AE%80%E4%BB%8B",
		"children": [
			{
				"title": "简介",
				"url": "https://go-kratos.dev/docs/",
				"children": []
			},
			{
				"title": "设计理念",
				"url": "https://go-kratos.dev/docs/intro/design",
				"children": []
			},
			{
				"title": "常见问题",
				"url": "https://go-kratos.dev/docs/intro/faq",
				"children": []
			}
		]
	},
	{
		"title": "框架组件",
		"url": "https://go-kratos.dev/docs/category/%E6%A1%86%E6%9E%B6%E7%BB%84%E4%BB%B6",
		"children": [
			{
				"title": "API 定义",
				"url": "https://go-kratos.dev/docs/component/api",
				"children": []
			},
			{
				"title": "配置",
				"url": "https://go-kratos.dev/docs/component/config",
				"children": []
			},
			{
				"title": "路由与负载均衡",
				"url": "https://go-kratos.dev/docs/component/selector",
				"children": []
			},
			{
				"title": "中间件",
				"url": "https://go-kratos.dev/docs/category/%E4%B8%AD%E9%97%B4%E4%BB%B6",
				"children": [
					{
						"title": "概览",
						"url": "https://go-kratos.dev/docs/component/middleware/overview",
						"children": []
					},
					{
						"title": "认证",
						"url": "https://go-kratos.dev/docs/component/middleware/auth",
						"children": []
					},
					{
						"title": "熔断器",
						"url": "https://go-kratos.dev/docs/component/middleware/circuitbreaker",
						"children": []
					},
					{
						"title": "日志",
						"url": "https://go-kratos.dev/docs/component/middleware/logging",
						"children": []
					}
				]
			},
			{
				"title": "传输协议",
				"url": "https://go-kratos.dev/docs/category/%E4%BC%A0%E8%BE%93%E5%8D%8F%E8%AE%AE",
				"children": [
					{
						"title": "概览",
						"url": "https://go-kratos.dev/docs/component/transport/overview",
						"children": []
					},
					{
						"title": "HTTP",
						"url": "https://go-kratos.dev/docs/component/transport/http",
						"children": []
					},
					{
						"title": "gRPC",
						"url": "https://go-kratos.dev/docs/component/transport/grpc",
						"children": []
					}
				]
			}
		]
	},
	{
		"title": "运维指南",
		"url": "https://go-kratos.dev/docs/category/%E8%BF%90%E7%BB%B4%E6%8C%87%E5%8D%97",
		"children": [
			{
				"title": "Docker",
				"url": "https://go-kratos.dev/docs/devops/docker",
				"children": []
			}
		]
	},
	{
		"title": "开源社区",
		"url": "https://go-kratos.dev/docs/category/%E5%BC%80%E6%BA%90%E7%A4%BE%E5%8C%BA",
		"children": [
			{
				"title": "贡献指南",
				"url": "https://go-kratos.dev/docs/community/contribution",
				"children": []
			},
			{
				"title": "文档维护",
				"url": "https://go-kratos.dev/docs/community/documentation",
				"children": []
			},
			{
				"title": "核心贡献者",
				"url": "https://go-kratos.dev/docs/community/contributors",
				"children": []
			}
		]
	}
]
```

在 `fetch.js` 中需要得到一个类似上面结构的 `menuList` 用于后续的抓取。

然后需要定义一个 `fetchPage` 函数，根据网页URL返回需要的页面元素，示例如下。

```javascript
// 导入项目的工具函数
import fetchPageDocument from "../../fetch_lib/fetch_page_document";

/**
 * 抓取页面
 *
 * @param {string} pageURL
 * @return {Promise<HTMLDivElement>}
 */
async function fetchPage(pageURL) {
    let doc = await fetchPageDocument(pageURL)
    /**
     *
     * @type {HTMLDivElement}
     */
    let divElement = doc.querySelector("div.markdown");//选择需要的DOM节点
    //此处还可以做一些额外操作，例如去除不需要的某些节点。
    return divElement;
}
```

最后的完整代码大概如下

```javascript
// 导入项目的工具函数
import fetchAndSave from "../../fetch_lib/fetch_and_save";
import fetchPageDocument from "../../fetch_lib/fetch_page_document";

//抓取页面的间隔时间(ms)
const sleepDuration = 2300

/**
 * 抓取页面
 *
 * @param {string} pageURL
 * @return {Promise<HTMLDivElement>}
 */
async function fetchPage(pageURL) {
    let doc = await fetchPageDocument(pageURL)
    /**
     *
     * @type {HTMLDivElement}
     */
    let divElement = doc.querySelector("div.markdown");//选择需要的DOM节点
    //此处还可以做一些额外操作，例如去除不需要的某些节点。
    return divElement;
}


//将节点加入到menuList
function parseMenuList(liElementList, menuList) {
    liElementList.forEach(liElement => {
        //..........todo.....
       	//............
        menuList.push(menuItem);
    })
}

(async () => {
    let menuList = [];
    //选择菜单dom节点列表
    let menuNodeList = document.querySelectorAll("*********");
    //将dom节点转化为menuInfo插入menuList(需要自己实现)
    parseMenuList(menuNodeList, menuList);
    //console.log(menuList)
    //console.log(JSON.stringify(menuList,null,"\t"))
    //执行抓取任务
    await fetchAndSave(menuList, sleepDuration, fetchPage);
})();
```

> **注意** `fetch.js` 中的代码并不能直接在浏览器中执行，因为上面的`import`在浏览器中是会找不到路径的。需要在web界面去复制抓取代码,web界面会自动把import的代码进行合并处理。