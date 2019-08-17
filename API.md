These are the methods exported by Preact 8.

```js
import { h, createElement,
  cloneElement, createRef, Component,
  render, rerender, options,
} from 'preact'
```

## On This Page

<a name="table-of-contents"></a>

- [On This Page](#on-this-page)
- [`h(nodeName, attributes=, ...args): !VNode`](#hnodename-stringfunctionattributes-objectargs-vnodearrayvnodestringnullbooleannumberundefinedstringnullbooleannumberundefined-vnode)
- [`cloneElement(vnode, props=, ...args): !VNode`](#cloneelementvnode-vnodeprops-objectargs-vnodearrayvnodestringnullbooleannumberundefinedstringnullbooleannumberundefined-vnode)
- [`createRef(): !Object`](#createref-object)
- [`render(vnode, parent, merge=): void`](#rendervnode-vnodeparent-elementmerge-element-void)
- [`rerender(): void`](#rerender-void)

<p align="center"><a href="#table-of-contents">
  [[/.documentary/section-breaks/0.svg]]
</a></p>

## <code><ins>h</ins>(</code><sub><br/>&nbsp;&nbsp;`nodeName: string|!Function,`<br/>&nbsp;&nbsp;`attributes=: Object,`<br/>&nbsp;&nbsp;`...args: !(VNode|Array<!VNode|string|null|boolean|number|undefined>|string|null|boolean|number|undefined),`<br/></sub><code>): <i>!VNode</i></code>
The pragma (rendering) function.

 - <kbd><strong>nodeName*</strong></kbd> <em><code>(string \| !Function)</code></em>: An element name. Ex: `div`, `a`, `span`, etc.
 - <kbd>attributes</kbd> <em>`Object`</em> (optional): Any attributes/props to set on the created element.
 - <kbd>...args</kbd> <em><code>!(<a href="VNode#type-vnode" title="Virtual DOM Node.">VNode</a> \| Array&lt;(<a href="VNode#type-vnode" title="Virtual DOM Node.">!VNode</a> \| string \| null \| boolean \| number \| undefined)&gt; \| string \| null \| boolean \| number \| undefined)</code></em> (optional): Additional arguments are taken to be children to append. Can be infinitely nested Arrays.

Alias: `createElement`.

<p align="center"><a href="#table-of-contents">
  [[/.documentary/section-breaks/1.svg]]
</a></p>

## <code><ins>cloneElement</ins>(</code><sub><br/>&nbsp;&nbsp;`vnode: !VNode,`<br/>&nbsp;&nbsp;`props=: Object,`<br/>&nbsp;&nbsp;`...args: !(VNode|Array<!VNode|string|null|boolean|number|undefined>|string|null|boolean|number|undefined),`<br/></sub><code>): <i>!VNode</i></code>
Clones the given VNode, optionally adding attributes/props and replacing its children.

 - <kbd><strong>vnode*</strong></kbd> <em><code><a href="VNode#type-vnode" title="Virtual DOM Node.">!VNode</a></code></em>: The virtual DOM element to clone.
 - <kbd>props</kbd> <em>`Object`</em> (optional): Attributes/props to add when cloning.
 - <kbd>...args</kbd> <em><code>!(<a href="VNode#type-vnode" title="Virtual DOM Node.">VNode</a> \| Array&lt;(<a href="VNode#type-vnode" title="Virtual DOM Node.">!VNode</a> \| string \| null \| boolean \| number \| undefined)&gt; \| string \| null \| boolean \| number \| undefined)</code></em> (optional): Any additional arguments will be used as replacement children.

<p align="center"><a href="#table-of-contents">
  [[/.documentary/section-breaks/2.svg]]
</a></p>

## <code><ins>createRef</ins>(): <i>!Object</i></code>
Just returns an object...?

<p align="center"><a href="#table-of-contents">
  [[/.documentary/section-breaks/3.svg]]
</a></p>

## <code><ins>render</ins>(</code><sub><br/>&nbsp;&nbsp;`vnode: !VNode,`<br/>&nbsp;&nbsp;`parent: Element,`<br/>&nbsp;&nbsp;`merge=: Element,`<br/></sub><code>): <i>void</i></code>
Render JSX into a `parent` Element.

 - <kbd><strong>vnode*</strong></kbd> <em><code><a href="VNode#type-vnode" title="Virtual DOM Node.">!VNode</a></code></em>: A (JSX) VNode to render.
 - <kbd><strong>parent*</strong></kbd> <em>`Element`</em>: DOM element to render into.
 - <kbd>merge</kbd> <em>`Element`</em> (optional): Attempt to re-use an existing DOM tree rooted at `merge`.

<p align="center"><a href="#table-of-contents">
  [[/.documentary/section-breaks/4.svg]]
</a></p>

## <code><ins>rerender</ins>(): <i>void</i></code>
Rerenders all rendered elements.
