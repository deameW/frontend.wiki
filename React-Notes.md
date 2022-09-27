Welcome to the frontend wiki!

---
marp: true
---

### 完整的 react-redux 逻辑

首先整个应用分为 UI 组件、容器组件、redux 仓库

1. redux 仓库包括 store, reducer, action
2. 容器组件连接了 UI 组件和 redux 仓库
3. UI 组件只负责渲染 redux 仓库中的数据，以及用户交互后改变 redux 仓库中数据的动作
   容器组件通过 MapStateToProps 和 MapDispatchToProps 将 redux 仓库中的状态和改变状态的方法传给 UI 组件。UI 组件可以通过 this.props.xxx 来访问。
   - 当调用 MapDispatchToProps 中的 Action 方法时，redux 会自动调用 dispatch 将 action 传递给 reducers。reducers 负责更新状态，redux 已经自动 subscribe 了 reducers 更新状态的操作。

---

### 登陆过程的 react-redux 例子

- UI 组件负责展示和记录用户操作
- 通过 connect 在此文件中生成容器组件
- 点击登录，UI 组件获取用户名，密码。调用 DipatchToProps 提供 LoginAction 的方法。
- 到达 LoginAction.js，负责发送网络请求，若返回 200 code。自动 dispatch 到 reducers。reducer 负责更新状态

---

### React Hooks

函数式组件除了 props 不能使用其他组件属性和生命周期，本质原因是没有 this。

- State Hook。
  [xxx,setXXX] = React.useState(initVlue)。
  xxx:状态；setXXX：用于更新状态的方法。(数组的解构赋值，名字随便写).
  setXXX 的两种写法：

  - setXXX(newVlue)
  - setXXX(value = > newValue),能够接受原本状态值，返回新的状态值。

- Effect Hook
  可以在函数式组件中使用生命周期钩子。
  React.useEffect(()=>{
  函数体 //相当于生命周期钩子
  })
- 在函数式组建中使用 ref:React.useRef()

---

### React Router6

最新发型的 6 版本，改动比较多。主要是 react-router-dom 包。

1. 一级路由

- 用<BrowserRoute>包裹整个 App 组件
- 路由连接<Navigate to="/hello"/>
- 注册路由

```
<Routes>
   <Route path="/hello" element={<组件/>}><Route/>
<Routes/>
```

---

2. 重定向

```
<Route path="*" element={<Navigate replace to="/login" />} /> #默认是push
```

3. 路由表

```
 const element = useRoute([
   {
      path:'/aboout',
      element:<About />
   }
   ])

```

一般把路由规则放到 src/routes 下

---

4. 路由传递参数
   模板字符串。

- 注册路由:

```
{
   path : "detail/:id/:title",
   element :<Detail />
}

```

- 跳转链接

```
<Link to = {`detail/${m.id}`/${m.title}}>{m.title}<Link/>
```

- 接收参数
  useParams Hook
