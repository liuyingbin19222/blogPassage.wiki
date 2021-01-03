- react 数据流:props 数据流是从顶部流向底部的，把组件看作一个函数的化 ， props 其实就是入参 ，组件内部是通过state 进行维护的，生命周期内所有的setState 会统一集中处理，所以最好不用滥用setState；另外，setState 是一个异步函数，详细的介绍在**后面补充**;在 《深入理解react技术栈》这本书中，作者使用了Tab 组件作为讲解例子，propTypes 是react 生命周期中极其重要的概念， propTypes 属于类型检查器，
```
class Greeting extends React.Component {
  render() {
    return (
      <h1>Hello, {this.props.name}</h1>
    );
  }
}

// 指定 props 的默认值：
Greeting.defaultProps = {
  name: 'Stranger'
};

// 渲染出 "Hello, Stranger"：
ReactDOM.render(
  <Greeting />,
  document.getElementById('example')
);
```
上面的代码渲染出的结果是“hello Stranger";

