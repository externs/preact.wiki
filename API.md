These are the methods exported by Preact 8.

```js
import { h, createElement,
  cloneElement, createRef, Component,
  render, rerender, options,
} from 'preact'
```

## API

<a name="table-of-contents"></a>

- [API](#api)
- [`h(nodeName: string|!Function, attributes=: Object, ...args: !(preact.VNode|Array<!preact.VNode>)): !preact.VNode`](#hnodename-stringfunctionattributes-objectargs-preactvnodearraypreactvnode-preactvnode)
- [`createElement(nodeName: string|!Function, attributes=: Object, ...args: !(preact.VNode|Array<!preact.VNode>)): !preact.VNode`](#createelementnodename-stringfunctionattributes-objectargs-preactvnodearraypreactvnode-preactvnode)
- [`cloneElement(vnode: !preact.VNode, props=: Object, ...args: !(preact.VNode|Array<!preact.VNode>)): !preact.VNode`](#cloneelementvnode-preactvnodeprops-objectargs-preactvnodearraypreactvnode-preactvnode)
- [`createRef(): !Object`](#createref-object)
- [`render(vnode: !preact.VNode, parent: Element, merge=: Element): void`](#rendervnode-preactvnodeparent-elementmerge-element-void)
- [`rerender(): void`](#rerender-void)

<p align="center"><a href="#table-of-contents">
  [[/.documentary/section-breaks/0.svg]]
</a></p>

## `h(`<br/>&nbsp;&nbsp;`nodeName: string|!Function,`<br/>&nbsp;&nbsp;`attributes=: Object,`<br/>&nbsp;&nbsp;`...args: !(preact.VNode|Array<!preact.VNode>),`<br/>`): !preact.VNode`
The pragma (rendering) function.

 - <kbd><strong>nodeName*</strong></kbd> <em>string|!Function</em> : An element name. Ex: `div`, `a`, `span`, etc.
 - <kbd>attributes</kbd> <em>Object</em> <small>(optional)</small>: Any attributes/props to set on the created element.
 - <kbd>...args</kbd> <em>!(preact.VNode|Array<!preact.VNode>)</em> <small>(optional)</small>: Additional arguments are taken to be children to append. Can be infinitely nested Arrays.


## `createElement(`<br/>&nbsp;&nbsp;`nodeName: string|!Function,`<br/>&nbsp;&nbsp;`attributes=: Object,`<br/>&nbsp;&nbsp;`...args: !(preact.VNode|Array<!preact.VNode>),`<br/>`): !preact.VNode`
The pragma (rendering) function. Alias of `h`.

 - <kbd><strong>nodeName*</strong></kbd> <em>string|!Function</em> : An element name. Ex: `div`, `a`, `span`, etc.
 - <kbd>attributes</kbd> <em>Object</em> <small>(optional)</small>: Any attributes/props to set on the created element.
 - <kbd>...args</kbd> <em>!(preact.VNode|Array<!preact.VNode>)</em> <small>(optional)</small>: Additional arguments are taken to be children to append. Can be infinitely nested Arrays.


## `cloneElement(`<br/>&nbsp;&nbsp;`vnode: !preact.VNode,`<br/>&nbsp;&nbsp;`props=: Object,`<br/>&nbsp;&nbsp;`...args: !(preact.VNode|Array<!preact.VNode>),`<br/>`): !preact.VNode`
Clones the given VNode, optionally adding attributes/props and replacing its children.

 - <kbd><strong>vnode*</strong></kbd> <em>!preact.VNode</em> : The virtual DOM element to clone.
 - <kbd>props</kbd> <em>Object</em> <small>(optional)</small>: Attributes/props to add when cloning.
 - <kbd>...args</kbd> <em>!(preact.VNode|Array<!preact.VNode>)</em> <small>(optional)</small>: Any additional arguments will be used as replacement children.


## `createRef(): !Object`
Just returns an object...?


## `render(`<br/>&nbsp;&nbsp;`vnode: !preact.VNode,`<br/>&nbsp;&nbsp;`parent: Element,`<br/>&nbsp;&nbsp;`merge=: Element,`<br/>`): void`
Render JSX into a `parent` Element.

 - <kbd><strong>vnode*</strong></kbd> <em>!preact.VNode</em> : A (JSX) VNode to render.
 - <kbd><strong>parent*</strong></kbd> <em>Element</em> : DOM element to render into.
 - <kbd>merge</kbd> <em>Element</em> <small>(optional)</small>: Attempt to re-use an existing DOM tree rooted at `merge`.


## `rerender(): void`
Rerenders all rendered elements.