## Packages
@arthur/react-model

## Usages
### Stores
```js
import { StoresProvider } from '@arthur/react-model';

const modelLoaders = {
  todos: () => import(/* webpackChunkName: "TodoModel" */ './models/todos');
  ...
};

const initialModels = ['todos'];

render(() => (
  <StoresProvider modelLoaders={modelLoaders} initialModels={initialModels}>
    <App />
  </StoresProvider>
));
```

### Model

```js
import { Model } from '@arthur/react-model';

const Todos = new Model({
  data: {
    list: [],
    error: null,
    isLoading: false,
  },
  actions: {
    getTodos: () => {
      this.isLoading = true;
      return fetch('/todos')
        .then(response => response.json())
        .then(todos => {
          this.list = todos;
          this.isLoading = false;
        });
    },
  },
});
```

### enhancer

```js
import { enhancer } from '@arthur/react-model';

enhancer({
  models: ['todos'],
  mapModelsToProps: (models) => {
    return {
      todos: models.todos.data,
    }
  },
  // list of functions running at componentDidMount, componentDidUpdate
  // return cleanup function running at componentWillUnmount
  effects: [
    ({ todos }) => {
      todos.getTodos()
    },
  ],
  render: () => {
    const { todos } = this.props;
    const { list } = todos;

    return (
      <div>
        {list.map(todo => <Todo {...todo} />}
      </div>
    );
  };
});
```

### render middle ware
Maybe we could compose components just like express-middleware ?
```js
const withDelay = (props, next) => {
  if (isLoading) {
    return null;
  }

  next(props);
}

```
