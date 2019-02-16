# React Fiber

## 思考
- 如何透過 React.createElement 轉換成 react elements object ? (React.createElement)
- 如何讓 traverse react fiber tree 的過程是可以暫停的？ (performUnitOfWork)
- 如何處理 reconcile？ (beginWork)
- 如何 batch 處理 setState ?
- 如何處理 class component 的 life cycles ?
- 如何處理 hooks ?

## 預備知識
### React Element
an object to describe the dom nodes of browser
```js
{
  $$typeof: Symbol(react.element),
  type: 'button',
  key: "1",
  props: {
    children: 'Update counter',
    onClick: () => { ... }
  }
}
```

### [Fiber nodes](https://github.com/facebook/react/blob/769b1f270e1251d9dbdce0fcbd9e92e502d059b8/packages/react-reconciler/src/ReactFiber.js#L85)
```js
{
  // a reference to the component instance, coming from `createDomElement` or `createInstance`
  stateNode: new HTMLSpanElement,
  type: "span",
  // for each existing fiber node, react creates an `alternate` node that constitutes the `workInProgress` tree when updates from `ReactDOM.render()` or `setState()`
  // most of time we'll have two fiber tree, `current` and `workInProgress` tree
  // `workInProgress` is built
  alternate: null,
  // Unique identifier with a group of children to help React figure out which items have changed
  key: "2",
  // a queue of state updates, callbacks and DOM updates
  updateQueue: null,
  // State of the fiber that was used to create the output
  memoizedState: null,
  // Props that have been updated from new data in React elements and need to be applied to child components or DOM elements
  pendingProps: {children: 0},
  // Props of the fiber that were used to create the output during the previous render
  memoizedProps: {children: 0},
  // Fiber Tags
  // - HOST_COMPONENT: the type will be string (the tag of the html element)
  // - CLASS_COMPONENT: the type will be a reference to the user defined class 
  // - HOST_ROOT
  tag: 5,
  // Effect Tag
  // when a fiber requires a change to DOM, react will set effectTag to `PLACEMENT`, `UPDATE` or `DELETION`
  effectTag: 0,
  // a linear list of fiber nodes with effects for quick iteration
  nextEffect: null
}
```

### Fiber tags
- HOST_COMPONENT: 代表 fiber type 會是 string, 即 HTML 的元件, ex: 'button', 'div'.
- CLASS_COMPONENT: 代表 fiber type 會是 reference, 指向 user 定義的 class component
- HOST_ROOT: 代表這個 fiber node 是整個 fiber tree 的 root

### Effect tags
實際上需要更新到 DOM 上面的行為
- PLACEMENT: 新增 node
- DELETION: 刪除 node
- UPDATE: 更新 node

### Global states
- updateQueue: 等待更新的列表
- nextUnitOfWork: 接下來要做的事情
- pendingCommit: 接下來要更新的 UI 上的事情

## 流程
<img src="https://cdn-images-1.medium.com/max/800/1*dZtg4-sSt_8FlmFWArAxkA.png" />
(圖片來源: Reference [1])

### 核心概念
1. `setState` 或 `ReactDOM.render` 觸發時, 會把 `更新` 放到 `updateQueue` 裡, 等到 browser 有空的時候再來處理
2. 每次從 `updateQueue` 拿出一個 `更新`, 每個更新都是新的 fiber tree 的 root
3. 每次 `更新` 都會透過 `workLoop` 根據舊的 fiber tree 產生新的 fiber tree
   - 每次透過 `performUnitOfWork` 處理一個 fiber node, 並返回下一個要處理的 fiber node
     - 順序是 `current` -> `child` -> `sibling`
   - 每個 fiber node 會把 props.children 或是 render function 產生新的 child elements 轉換成 child fibers
     - 轉換過程中會在每個 fiber node 打上 effectTag, 用來決定如何更新的 UI 上
     - 同時會把 effect 搜集起來, 以利後續的更新 
4. 根據 effects list 來將所有 effect 更新到 UI 上
   - 新增一個 dom
   - 更新既有的 dom 的 attributes
   - 移除一個 dom

### Phases
整個 reconcile 個過程分為兩個階段
1. render (asynchronously)
   - 當觸發 `setState` 或 `ReactDOM.render` 的時候, 找出需要更新到 UI 的部分
2. commit (synchronous)
   - 將需要的部份實際上更新到 UI 上

### scheduleUpdate
當觸發 `setState` 的時候, 會將要更新的 component 及新的 state 先存起來, 等到 browser 有空的時候再來處理.
```js
// Component.js
class Component {
  ...
  setState(partialState) {
    scheduleUpdate(this, partialState);
  }
}

// reconciler.js
const updateQueue = [];

function scheduleUpdate(instance, partialState) {
  updateQueue.push({
    from: 'CLASS_COMPONENT',
    instance,
    partialState,
  });

  requestIdleCallback(performWork)
}
```

### performWork
1. 執行 workLoop 會在有限的時間內去處理等待更新的 component
2. 如果時間結束後還有沒有處理完的工作, 就再等下次 browser 有空的時候把剩下的工作做完
```js
function performWork(deadline) {
  workLoop(deadline);
  if (nextUnitOfWork || updateQueue.length > 0) {
    requestIdleCallback(performWork);
  }
}
```

### workLoop
如果有時間的話, 就把等待更新的 state 處理一下, 主要分成三個部分:
1. resetNextUnitOfWork: 如果現在沒事, 就來準備接下來要做的工作, 即 root of next wipFiber tree
   ```js
   nextUnitOfWork = {
     tag,
     stateNode,
     props,
     alternate,
   };
   ```
2. performUnitOfWork: 處理接下來要做的事情
3. commitAllWork: 將 virtual dom 的 diff 實際更新到 UI 上
```js
nextUnitOfWork = null;

function workLoop(deadline) {
  if (!nextUnitOfWork) {
    resetNextUnitOfWork();
  }

  // 根據舊的 wipFiber tree 和新的 props & state
  // 從新的 wipFiber root 開始 traverse
  // 透過 reconcile 的機制, 產生新的 child elements, 再將其轉成新的 child fibers
  // 如果上次的 wipFiber tree 來不及做完, 就從上次的存檔繼續
  while (nextUnitOfWork && deadline.timeRemaining() > ENOUGH_TIME) {
    nextUnitOfWork = performUnitOfWork(nextUnitOfWork);
  }

  // pendingCommit 即新的 wipFiber tree 的 root
  // 當 root 呼叫 `completeWork` 把自己完成的時候, 才會把 pendingCommit 指向自己
  // 亦即 wipFiber tree 完成的時候, 才會把所有的變更 (effects) 更新的 UI 上
  if (pendingCommit) {
    commitAllWork(pendingCommit);
  }
}
```

### resetNextUnitOfWork
1. 當上一個更新處理完時才會觸發
2. 從等待處理的更新列表拿一個出來做
3. 將下一個更新轉換成 `nextUnitOfWork`, 即 fiber, 同時也是新的 `wipFiber` tree 的 root
4. 每個新的 `wipFiber` tree 一定是從 `root` 開始, 然後快速找到實際上觸發更新的 node
```js
function resetNextUnitOfWork() {
  const update = updateQueue.shift();
  if (!update) {
    return;
  }

  // Copy the setState parameter from the update payload to the corresponding fiber
  if (update.partialState) {
    // recall: instance 就是觸發更新的 component
    update.instance.__fiber.partialState = update.partialState;
  }

  const root =
    update.from == HOST_ROOT
      ? update.dom._rootContainerFiber
      : getRoot(update.instance.__fiber);

  nextUnitOfWork = {
    // 代表他是新的 fiber tree 的 root fiber node
    tag: HOST_ROOT,
    // 實際上這個 fiber 對應到的 dom instance, ex: new HTMLSpanElement, new Button, ...etc
    stateNode: update.dom || root.stateNode,
    // newProps 是從 ReactDOM.render 觸發的更新來的
    props: update.newProps || root.props,
    // old fiber tree
    alternate: root
  };
}
```

### performUnitOfWork
- traverse wipFiber tree 的過程
- 每次處理一個 fiber node, 並回傳下一個要處理的 fiber node
- 順序如下:
1. beginWork(自己)
2. 如果有 child, 就把 child 作為下一個要處理的 fiber node
3. 如果 child 都做完了, 就 completeWork(自己)
4. 如果有 silbing, 就把 sibling 作為下一個要處理的 fiber node
5. 如果 child 和 sibling 都做完了, 就往 parent 走, 直到所有 fiber node 都處理完了
```js
function performUnitOfWork(wipFiber) {
  beginWork(wipFiber);
  if (wipFiber.child) {
    return wipFiber.child;
  }

  // No child, we call completeWork until we find a sibling
  let uow = wipFiber;
  while (uow) {
    completeWork(uow);
    if (uow.sibling) {
      // Sibling needs to beginWork
      return uow.sibling;
    }
    uow = uow.parent;
  }
}
```

### beginWork
根據 fiber 的 tag 來決定如何 create 新的 children fibers
- host component
  - 透過 `reconcileChildrenArray` 把 props.children 從 react elements 轉成 fibers
- class component
  - 如果沒有必要更新, 就直接從 old fiber tree 把 children fibers clone 過來
  - 如果需要更新
    - 透過 render function 產生新的 children
    - 再透過 `reconcileChildrenArray` 把新的 children 從 react elements 轉成 fibers
```js
function beginWork(wipFiber) {
  if (wipFiber.tag == CLASS_COMPONENT) {
    updateClassComponent(wipFiber);
  } else {
    updateHostComponent(wipFiber);
  }
}

function updateHostComponent(wipFiber) {
  if (!wipFiber.stateNode) {
    wipFiber.stateNode = createDomElement(wipFiber);
  }

  const newChildElements = wipFiber.props.children;
  reconcileChildrenArray(wipFiber, newChildElements);
}

function updateClassComponent(wipFiber) {
  let instance = wipFiber.stateNode;
  if (instance == null) {
    // Call class constructor
    instance = wipFiber.stateNode = createInstance(wipFiber);
  } else if (wipFiber.props == instance.props && !wipFiber.partialState) {
    // No need to render, clone children from last time
    cloneChildFibers(wipFiber);
    return;
  }

  instance.props = wipFiber.props;
  instance.state = Object.assign({}, instance.state, wipFiber.partialState);
  wipFiber.partialState = null;

  const newChildElements = wipFiber.stateNode.render();
  reconcileChildrenArray(wipFiber, newChildElements);
}

function reconcileChildrenArray(wipFiber, newChildElements) {
  const elements = arrify(newChildElements);

  let index = 0;

  // 現在是要把 child elements 轉成 child fibers
  // 所以舊 fiber 的初始值即為舊的 fiber node 的 child
  let oldFiber = wipFiber.alternate ? wipFiber.alternate.child : null;
  let newFiber = null;

  // traverse 所有 child elements 生成新的 child fibers
  while (index < elements.length || oldFiber != null) {
    const prevFiber = newFiber;
    const element = index < elements.length && elements[index];
    const sameType = oldFiber && element && element.type == oldFiber.type;

    // 如果 type 一樣, 只需更新 props 和 parent
    if (sameType) {
      newFiber = {
        type: oldFiber.type,
        tag: oldFiber.tag,
        stateNode: oldFiber.stateNode,
        props: element.props,
        parent: wipFiber,
        alternate: oldFiber,
        partialState: oldFiber.partialState,
        effectTag: UPDATE
      };
    }

    // 如果 type 不一樣要做兩件事
    // 1. 有新的 element: 之後要新增一個 element 到 dom 上
    // 2. 有舊的 fiber: 之後要從 dom 上把舊的 element 移除
    if (element && !sameType) {
      newFiber = {
        type: element.type,
        tag:
          typeof element.type === "string" ? HOST_COMPONENT : CLASS_COMPONENT,
        props: element.props,
        parent: wipFiber,
        effectTag: PLACEMENT
      };
    }

    if (oldFiber && !sameType) {
      oldFiber.effectTag = DELETION;
      wipFiber.effects = wipFiber.effects || [];
      wipFiber.effects.push(oldFiber);
    }

    if (oldFiber) {
      oldFiber = oldFiber.sibling;
    }

    if (index == 0) {
      wipFiber.child = newFiber;
    } else if (prevFiber && element) {
      prevFiber.sibling = newFiber;
    }

    index++;
  }
}

function cloneChildFibers(parentFiber) {
  const oldFiber = parentFiber.alternate;
  if (!oldFiber.child) {
    return;
  }

  let oldChild = oldFiber.child;
  let prevChild = null;

  // clone 的過程只需要把 parent 更新成新的 parent fiber node
  while (oldChild) {
    const newChild = {
      type: oldChild.type,
      tag: oldChild.tag,
      stateNode: oldChild.stateNode,
      props: oldChild.props,
      partialState: oldChild.partialState,
      alternate: oldChild,
      parent: parentFiber
    };
    if (prevChild) {
      prevChild.sibling = newChild;
    } else {
      parentFiber.child = newChild;
    }
    prevChild = newChild;
    oldChild = oldChild.sibling;
  }
}
```

### completeWork
1. 如果整個 wipFiber tree 尚未完成, 則收集 effects, 方便後續的更新
2. 如果整個 wipFiber tree 已經完成, 則把 `pendingCommit` 指向 root, 準備更新到 UI 上
```js
function completeWork(fiber) {
  if (fiber.tag == CLASS_COMPONENT) {
    fiber.stateNode.__fiber = fiber;
  }

  if (fiber.parent) {
    const childEffects = fiber.effects || [];
    const thisEffect = fiber.effectTag != null ? [fiber] : [];
    const parentEffects = fiber.parent.effects || [];
    fiber.parent.effects = parentEffects.concat(childEffects, thisEffect);
  } else {
    pendingCommit = fiber;
  }
}
```

### commitAllWork
```js
function commitAllWork(fiber) {
  fiber.effects.forEach(f => {
    commitWork(f);
  });
  fiber.stateNode._rootContainerFiber = fiber;
  nextUnitOfWork = null;
  pendingCommit = null;
}
```

### commitWork
```js
function commitWork(fiber) {
  if (fiber.tag == HOST_ROOT) {
    return;
  }

  let domParentFiber = fiber.parent;

  // 找到這個 fiber 實際上 DOM 的 parent element, 而不是 virtual dom
  while (domParentFiber.tag == CLASS_COMPONENT) {
    domParentFiber = domParentFiber.parent;
  }
  const domParent = domParentFiber.stateNode;

  if (fiber.effectTag == PLACEMENT && fiber.tag == HOST_COMPONENT) {
    domParent.appendChild(fiber.stateNode);
  } else if (fiber.effectTag == UPDATE) {
    updateDomProperties(fiber.stateNode, fiber.alternate.props, fiber.props);
  } else if (fiber.effectTag == DELETION) {
    commitDeletion(fiber, domParent);
  }
}
```

## Others

## References
- [1] [Didact Fiber: Incremental reconciliation](https://engineering.hexacta.com/didact-fiber-incremental-reconciliation-b2fe028dcaec)
- [2] [Inside Fiber: in-depth overview of the new reconciliation algorithm in React](https://medium.com/react-in-depth/inside-fiber-in-depth-overview-of-the-new-reconciliation-algorithm-in-react-e1c04700ef6e)