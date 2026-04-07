# 前端



## 前端post数据的发送格式：

### 1. **none**

- **说明**：不发送请求体（Body）。
- **适用场景**：不需要传递请求体的 POST 请求（很少见，通常 GET 用这个）。

------

### 2. **form-data**

- **说明**：以 `multipart/form-data` 格式发送，用于上传文件或键值对数据。
- **适用场景**：
  - 表单上传（带文件的 `<form enctype="multipart/form-data">`）
  - 发送带文件的表单数据，如用户上传头像、图片等

------

### 3. **x-www-form-urlencoded**

- **说明**：以 `application/x-www-form-urlencoded` 格式发送数据。

前端**不是**将 `x-www-form-urlencoded` 格式的数据放在 **GET 请求的 Body** 中发送，而是将这种格式的数据放在了 **URL 的 Query 参数** 中发送，这是 GET 请求的 **标准传参方式**。

- **适用场景**：
  - 类似网页中普通的表单提交方式（不含文件）
  - 请求体是 `key1=value1&key2=value2` 这种格式
  - 登录、注册接口很常见这种形式

------

### 4. **raw**

- **说明**：手动输入原始数据内容，可以是 JSON、XML、Text 等。

- **适用场景**：

  - 前后端 JSON 通信（最常见）

  - 发送结构化数据，如：

    ```
    json
    
    
    复制编辑
    {
      "username": "tuche",
      "password": "123456"
    }
    ```

  - 发送 XML 时选择 `Text`，内容为 XML 格式

------

### 5. **binary**

- **说明**：以二进制形式发送数据（如直接上传一个文件）。
- **适用场景**：
  - 上传文件，且不需要带其他参数
  - 比如上传一个 `.jpg` 或 `.pdf` 文件作为请求体

------

### 6. **GraphQL**

- **说明**：专用于发送 GraphQL 请求。

- **适用场景**：

  - 后端接口使用 GraphQL 语法，形如：

    ```
    graphql
    
    
    复制编辑
    {
      user(id: 1) {
        name
        age
      }
    }
    ```



## 构建vite项目的步骤

### 1.（可选）检查 Node.js 和 npm 版本，确保 >=14
node -v
npm -v

### 2. 初始化项目（这里用 npm，也可改成 yarn）
npm create vite@latest my-vue-app -- --template vue

### 3. 进入项目目录
cd my-vue-app

### 4. 安装依赖
npm install

### 5. 启动开发服务器
npm run dev

### 6. 生产环境构建
npm run build

### 7. 本地预览构建结果
npm run preview



## 前端导航

### 一、声明式导航（模板中使用组件/标签）

| 方式            | 语法                                                         | 说明                                                         |
| --------------- | ------------------------------------------------------------ | ------------------------------------------------------------ |
| `<router-link>` | `<router-link to="/home">首页</router-link>` `<router-link :to="{ name:'BlogDetail', params:{id:1} }">详情</router-link>` | —— 渲染成 `<a>`，自动拦截 SPA 内跳转； —— 支持动态参数、命名路由、query； —— 可以自定义 `active-class`，SEO／可访问性好。 |
| 普通 `<a>`      | `<a :href="`/blog/${id}`">链接</a>`                          | —— 不走 Vue Router，浏览器会完整刷新页面； —— 适合跳到外部站点或下载链接。 |

### 二、编程式导航（JS 代码中调用 API）

| 方法                     | 语法                                                         | 场景举例                                                     |
| ------------------------ | ------------------------------------------------------------ | ------------------------------------------------------------ |
| `router.push`            | `router.push('/home')` `router.push({ name:'BlogDetail', params:{id} })` | —— 登录后、表单提交后、点击事件里跳转； —— 支持字符串和对象两种写法。 |
| `router.replace`         | `router.replace('/login')`                                   | —— 用来替换当前记录（不保留浏览历史），常用于强制重定向、登录跳转。 |
| `router.back/forward/go` | `router.back()` `router.forward()` `router.go(-1)`           | —— 浏览器前进/后退； —— `go(n)` 可跳转任意历史位置。         |

------

### 三、路由配置中自动跳转

| 方式       | 配置示例                                                     | 用途                                                         |
| ---------- | ------------------------------------------------------------ | ------------------------------------------------------------ |
| `redirect` | `js<br>{ path:'/', redirect:'/home' }<br>`                   | —— 把访问某个 `path` 的请求自动重定向到新 `path`；           |
| `alias`    | `js<br>{ path:'/user/:id', alias:'/u/:id', component:User }<br>` | —— 给一条路由多起一个别名； —— URL 保持别名不变，组件直接渲染。 |

------

### 四、路由守卫里导航（权限校验 / 条件跳转）

```
js


复制编辑
router.beforeEach((to, from, next) => {
  if (to.meta.requiresAuth && !isLoggedIn()) {
    next({ path:'/login', query:{ redirect: to.fullPath } })
  } else {
    next()
  }
})
```

- **用途**：在路由切换前做拦截，决定是否允许通行；
- **`next()`**：放行；**`next('/login')`**：强制跳转。



深度选择器：对component组件里的元素进行选择

```
::v-deep p {
  color: blue;
}
或
:deep(.header #popularBlog .header-link) {
    color: #409eff;
}
```

下面把我们示例中出现的几种函数定义方式和它们的核心特点做个表格式总结，帮助你理清差异：



| 定义方式               | 语法示例                                     | 提前调用（Hoist） | `this` 绑定               | 主要特点                                                     |
| ---------------------- | -------------------------------------------- | ----------------- | ------------------------- | ------------------------------------------------------------ |
| **函数声明**           | `js<br>function formatDate(str) { … }`       | 可以              | 运行时动态（调用者决定）  | • 可在定义前调用 • 有内置 `arguments` 对象 • 可作为构造函数  |
| **函数表达式（普通）** | `js<br>const fn = function(x) { … }`         | 不可              | 运行时动态                | • 不可提前调用 • 有 `arguments` • 也可作为构造函数           |
| **箭头函数**           | `js<br>const fn = (x) => { … }`              | 不可              | 继承外层上下文（lexical） | • 语法最简洁 • 无 `arguments` • 无法用作构造函数 • 不能动态绑定 `this` |
| **Async 函数声明**     | `js<br>async function f() { … }`             | 可以              | 同函数声明                | • 返回一个 `Promise` • 体内可用 `await`                      |
| **Async 箭头函数**     | `js<br>const toggleLike = async id => { … }` | 不可              | 继承外层上下文            | • 返回 `Promise` • 同步写异步逻辑，非常简洁                  |
| **模板内联箭头回调**   | `vue<br>@click="() => likeBlog(id)"`         | —                 | 继承外层上下文            | • 每次点击都新建一个闭包 • Vue 不再自动传入事件对象 • 适合“多逻辑/多参”场景 |

------

### 对照我们的示例

1. **`function formatDate(str)`**

   - 经典函数声明，能在上方直接调用。

2. **`const likeBlog = async () => { … }`**

   - Async 箭头函数，闭包里读 `blog.value.id`，不用考虑 `this`。

3. **`export const toggleLike = async blogId => { … }`**

   - 模块导出的 Async 箭头函数，显式以参数方式接收 `blogId`。

4. **模板里直接绑定**

   ```
   vue
   
   
   复制编辑
   <el-button @click="likeBlog">赞同</el-button>
   ```

   - Vue 会自动执行 `likeBlog(event)`，但因为 `likeBlog` 没声明参数，`event` 会被忽略。

5. **模板里带参调用**

   ```
   vue
   
   
   复制编辑
   <el-button @click="likeBlog(blog.id)">赞同</el-button>
   ```

   - Vue 执行 `likeBlog(blog.id)`，把 `blog.id` 当第一个参数传入。

6. **模板里箭头包一层**

   ```
   vue
   
   复制编辑
   <el-button @click="() => likeBlog(blog.id)">赞同</el-button>
   ```
   
- 点击时先调用匿名箭头函数，再在函数体里调用 `likeBlog(blog.id)`；不会自动拿 `event`，比直接带参多了一层闭包。



前端请求后端接口的格式



vue的命令

vue-for

vue-is

vue-model

v-bind

v-if



路由定义的格式



onMounted()挂载执行



```
怎么将这个函数获得的数据赋值给
const blogs = ref([])    

export const listBlog = async () => {   
const res = await request.get('/blog/listBlog')    
const { code, data, msg } = res.data    
if (code !== 10000) {  
// 10000 is the success code      
// If the code is not success, reject the promise and show the message      
return Promise.reject(new Error(msg || '获取博客列表失败，请重试'))    
} return data
}


```

你只需要在组件的 `setup` 中调用 `listBlog`，然后把返回的数据赋给 `blogs.value` 即可。下面给你两种常见写法：

------

### 方式一：`onMounted` + 普通 `setup`

```
<script setup>
import { ref, onMounted } from 'vue'
import { listBlog } from '@/api/blog'  // 根据你实际文件路径调整

const blogs = ref([])

onMounted(async () => {
  try {
    const data = await listBlog()
    blogs.value = data    // ✅ 将接口返回的数组赋给 ref
  } catch (err) {
    console.error('获取博客列表失败：', err)
  }
})
</script>

<template>
  <div>
    <el-card v-for="blog in blogs" :key="blog.id" class="mb-2">
      <h3>{{ blog.title }}</h3>
      <p>{{ blog.content }}</p>
    </el-card>
  </div>
</template>
```

------

### 方式二：`<script setup>` 中的 “异步 setup”

```
<script setup lang="ts">
import { ref } from 'vue'
import { listBlog } from '@/api/blog'

const blogs = ref([])

// 这里直接在顶层用 await（Vue 3.2+ 支持）
blogs.value = await listBlog()
</script>

<template>
  <div>
    <el-card v-for="blog in blogs" :key="blog.id" class="mb-2">
      <h3>{{ blog.title }}</h3>
      <p>{{ blog.content }}</p>
    </el-card>
  </div>
</template>
```

------

### 关键点

1. **ref 的值要通过 `.value` 读写**：`blogs.value = data`。
2. 在普通 `setup` 里，不能顶层直接用 `await`，要放在 `onMounted`（或自己封装的异步函数）里。
3. 如果你项目支持 **顶层 await**（Vue 3.2+ 的 `<script setup>` 默认支持），可以直接在脚本顶部用 `await`。

这样就能把后端拿到的数组自动渲染到模板中了。



原生的点击事件对象event是啥，我为什么要拿到他



原生的点击事件对象（通常我们在方法里写成 `event` 或 `e`）其实就是浏览器在你点击按钮、链接、输入框等 DOM 元素时，自动传给回调函数的一个 **`MouseEvent`**（鼠标事件）实例。它封装了这次点击的所有信息，比如：

- **`event.target`**：被点击的 DOM 元素
- **`event.currentTarget`**：绑定了监听器的 DOM 元素
- **坐标信息**：`event.clientX`、`event.clientY`（相对于可视区的位置）
- **按键状态**：`event.ctrlKey`、`event.shiftKey` 等，告诉你点击时是否按着 Ctrl、Shift…
- **`event.preventDefault()`**：如果是 `<a href="…">` 或者 `<form>`，可以阻止它默认跳转/提交
- **`event.stopPropagation()`**：阻止事件冒泡到父级元素

------

### 什么时候需要用到它？

1. **阻止默认行为**

   ```
   vue
   
   
   复制编辑
   <a href="/logout" @click="logout">退出</a>
   ```

   ```
   js
   
   
   复制编辑
   const logout = (event) => {
     event.preventDefault()   // 阻止 a 标签真的跳转
     // 再做异步登出请求…
   }
   ```

2. **阻止冒泡**
    假设你在列表的每一项上都绑定了点击事件，又在子按钮上也有点击：

   ```
   vue
   
   
   复制编辑
   <li @click="selectItem">
     <button @click="editItem">编辑</button>
   </li>
   ```

   如果想点“编辑”按钮时 **不** 触发 `selectItem`：

   ```
   js
   
   
   复制编辑
   const editItem = (event) => {
     event.stopPropagation()
     // 执行编辑逻辑
   }
   ```

3. **拿到点击位置或按键状态**

   - 地图或画布里，根据 `clientX/Y` 绘制标记。
   - 判断用户点的时候有没有按住 Shift/Ctrl，做多选或特殊交互。

4. **拿到事件源DOM**
    某些场景，你会在一个容器上绑定委托事件，需要知道到底点击的是哪一个子元素：

   ```
   js
   
   
   复制编辑
   const onClickContainer = (event) => {
     const clicked = event.target  // 真正被点击的子元素
     // 根据类名、data-属性等做不同处理
   }
   ```

------

### 如果只是简单“点赞”

像你这个 `likeBlog` 场景，只要把业务 ID 从状态里拿出来去请求接口，就 **不需要** 拿到 `event`。
 直接写：

```
vue


复制编辑
<el-button @click="likeBlog">赞同</el-button>
```

就足够了。

只有当你在点击同时还要做上面那些 “阻止默认/冒泡”、“拿坐标”、“判断按键” 或“事件委托” 等工作时，才会在方法签名里写：

```
vue


复制编辑
<el-button @click="likeBlog($event)">赞同</el-button>
```

并在方法里：

```
js


复制编辑
const likeBlog = (event) => {
  event.preventDefault()
  // …剩下跟点赞无关的额外逻辑
}
```

------

**总结**：

- **`event`** 是浏览器给你的「这次点击」所有信息的集合。
- **简单业务**（从状态里读 ID 发接口）没必要用它。
- **复杂交互**（需要阻止默认/冒泡、拿坐标或判断按键、委托场景）时，才把它当参数拿进来。



箭头函数和普通函数



ts配置



导入方式

- **对于 CommonJS（如 `path`）**：
  - 不能用 `import foo from 'bar'`（这是 ESM 的语法）
  - 必须用 `import * as foo from 'bar'`
- **对于 ESM（如 `@vitejs/plugin-vue`）**：
  - 正常使用 `import vue from '@vitejs/plugin-vue'` 没问题



项目结构

shims-vue.d.ts 这个文件是干嘛的

`shims-vue.d.ts`（或者有的项目里叫 `vue-shims.d.ts`、`env.d.ts`）主要是告诉 TypeScript：

1. **“.vue” 文件不是普通的脚本，而是一个 Vue 组件模块**
    默认情况下，TS/IDE 只认 `.ts`、`.js`、`.d.ts`，遇到 `import Foo from './Foo.vue'` 会报 “找不到模块” 的错。`shims-vue.d.ts` 通过下面这段声明，告诉它：

   ```
   ts
   
   
   复制编辑
   declare module '*.vue' {
     import { DefineComponent } from 'vue'
     const component: DefineComponent<{}, {}, any>
     export default component
   }
   ```

   - `declare module '*.vue'`：匹配所有以 `.vue` 结尾的导入
   - `DefineComponent<{}, {}, any>`：告诉 TS 这些模块导出的默认是一个 Vue 组件类型

2. **让编辑器（VSCode、WebStorm 等）对 `.vue` 文件提供正确的类型推断和语法高亮**

   - 在 `.vue` 里写 `<script lang="ts">` 时，TS 就能根据上面定义知道 `<template>`、`props`、`emits` 等属于组件类型，不会一堆红线。

3. **配合 `tsconfig.json` 中的 `include: ['src/\**/\*.vue']` 一起生效**

   - TS 编译器会扫描到这个声明文件，就不会再报找不到模块或类型的错误。



# 后端

当你遇到依赖版本冲突或下载失败时，可以使用 `-U` 强制 Maven 更新依赖

```
mnv clean install -U
```





mapper当中foreach的批量插入

```
<!-- 批量插入关联 -->
<insert id="insertBatchTags" parameterType="map">
  INSERT INTO blog_tag(blog_id, tag_id)
  <foreach collection="tagIds" item="tid" separator=",">
    (#{blogId}, #{tid})
  </foreach>
</insert>
```



解决文章主键没有生成，但是要将标签于文章关联的问题

这是 JDBC 和 MyBatis 配合数据库「自增主键」时的一个便捷特性——当你在 `<insert>` 里配置了

```
xml


复制编辑
<insert id="insertBlog"
        parameterType="com.example.pojo.Blog"
        useGeneratedKeys="true"
        keyProperty="id">
  INSERT INTO blog (user_id, title, content, …)
  VALUES (#{userId}, #{title}, #{content}, …)
</insert>
```

MyBatis 在内部做了两件事：

1. **JDBC 打开 `RETURN_GENERATED_KEYS`**
   - 在执行 `INSERT` 时，MyBatis 会让 JDBC `PreparedStatement` 带上 `Statement.RETURN_GENERATED_KEYS` 标志，告诉数据库“我想要拿到这条记录的自增主键”。
2. **自动调用 `getGeneratedKeys()` 并反射赋值**
   - `statement.executeUpdate()` 完成后，MyBatis 会自动调用 `statement.getGeneratedKeys()`，拿到数据库返回的自增主键值（MySQL 就是 `LAST_INSERT_ID()`）。
   - 然后它根据你在 `<insert>` 上写的 `keyProperty="id"`，通过反射把这个主键值填到你传进来的 `blog` 对象的 `id` 属性上。

因此，紧接着下面这句：

```
java


复制编辑
blogMapper.insertBlog(blog);      // 执行完毕后
Long blogId = blog.getId();       // 就已经拿到数据库生成的主键值了
```

不用再额外去 `select LAST_INSERT_ID()`，MyBatis 已经帮你自动完成了这一步。

### Spring security

#### 组件

**SecurityConfig**：配置访问权限和注册过滤链，注册密码加密器，添加实现的过滤器

**PasswordEncoderConfig：**实现密码的加密算法，全局配置

**JwtAuthenticationFilter：**

**MyUserDetailService：**负责与后端数据库进行交互，获取用户详细数据

**SecurityUser:** 用于存储用户当前的认证信息

#### 认证过程：

登陆：

1. 前端发送post请求，后端接口使用authenticationMananger进行认证，交给JwtAuthenticationFilter当中的authenticationProvider处理；被Spring Security的FilterChainProxy捕获，进入FilterChain
2. 对于login过程，有FilterChain当中UsernamePasswordAuthenticationFilter进行处理
3. 使用MyUserDetailService获取后端数据库该用户的具体信息
4. 使用encoder和该前端发送来的用户数据进行比对
5. 认证成功则会创建一个Authentication对象，这个对象加入securitycontext当中，后端可以通过其中存储的信息获取到用户的权限



### 动态SQL

```
<select id="selectUsersByConditions" resultType="com.example.User">
    SELECT id, username, email
    FROM user
    <where>
        <if test="username != null and username != ''">
            AND username LIKE CONCAT('%', #{username}, '%')
        </if>
        <if test="email != null and email != ''">
            AND email = #{email}
        </if>
        </where>
    ORDER BY id DESC
</select>
```

```
<update id="updateUser" parameterType="com.example.User">
    UPDATE user
    <set>
        <if test="username != null and username != ''">
            username = #{username},
        </if>
        <if test="email != null and email != ''">
            email = #{email},
        </if>
        </set>
    WHERE id = #{id}
</update>
```

```
<delete id="deleteUsersByIds">
    DELETE FROM user
    WHERE id IN
    <foreach item="id" collection="list" open="(" separator="," close=")">
        #{id}
    </foreach>
</delete>
```

```
<insert id="batchInsertUsers" parameterType="java.util.List">
    INSERT INTO user (username, email) VALUES
    <foreach item="user" collection="list" separator=",">
        (#{user.username}, #{user.email})
    </foreach>
</insert>
```

