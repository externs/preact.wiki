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
  * [`PreactProps`](#type-preactprops)
  * [`AcceptedChild`](#type-acceptedchild)
- [`h(nodeName, attributes=, ...args): !VNode`](#hnodename-stringfunctionattributes-preactpropsargs-acceptedchildarrayacceptedchild-vnode)
- [`cloneElement(vnode, props=, ...args): !VNode`](#cloneelementvnode-vnodeprops-preactpropsargs-acceptedchildarrayacceptedchild-vnode)
- [`createRef(): !Object`](#createref-object)
- [`render(vnode, parent, merge=): void`](#rendervnode-vnodeparent-elementmerge-element-void)
- [`rerender(): void`](#rerender-void)

<p align="center"><a href="#table-of-contents">
  [[/.documentary/section-breaks/0.svg]]
</a></p>

There are special properties that can be passed to the Preact component. They are defined in the _PreactProps_ type to prevent renaming by the compiler, but this type extends _Object_.

__<a name="type-preactprops">`PreactProps`</a> extends `Object`__
<table>
 <thead><tr>
  <th>Name</th>
  <th>Type &amp; Description</th>
 </tr></thead>
 <tr>
  <td rowSpan="3" align="center"><ins>dangerouslySetInnerHTML</ins></td>
  <td><em>{ _\_html: * }</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   Sets HTML of the node without escaping the contents.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><ins>ref</ins></td>
  <td><em>function(?)</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   The reference callback for the node.
  </td>
 </tr>
</table>

<p align="center"><a href="#table-of-contents">
  [[/.documentary/section-breaks/1.svg]]
</a></p>

Accepted children are _VNode_s and primitives, and arrays of them.

<code>(<a href="VNode#type-vnode" title="Virtual DOM Node.">VNode</a> \| string \| boolean \| number \| undefined)</code> __<a name="type-acceptedchild">`AcceptedChild`</a>__: A child node that can be passed to some methods.

<p align="center"><a href="#table-of-contents">
  [[/.documentary/section-breaks/2.svg]]
</a></p>

## <code><ins>h</ins>(</code><sub><br/>&nbsp;&nbsp;`nodeName: string|!Function,`<br/>&nbsp;&nbsp;`attributes=: PreactProps,`<br/>&nbsp;&nbsp;`...args: AcceptedChild|Array<AcceptedChild>,`<br/></sub><code>): <i>!VNode</i></code>
The pragma (rendering) function.

 - <kbd><strong>nodeName*</strong></kbd> <em><code>(string \| !Function)</code></em>: An element name. Ex: `div`, `a`, `span`, etc.
 - <kbd>attributes</kbd> <em><code>[PreactProps](#type-preactprops)</code></em> (optional): Any attributes/props to set on the created element.
 - <kbd>...args</kbd> <em><code>(<a href="#type-acceptedchild" title="A child node that can be passed to some methods.">AcceptedChild</a> \| Array&lt;<a href="#type-acceptedchild" title="A child node that can be passed to some methods.">AcceptedChild</a>&gt;)</code></em> (optional): Additional arguments are taken to be children to append. Can be infinitely nested Arrays.

Alias: `createElement`.

<p align="center"><a href="#table-of-contents">
  [[/.documentary/section-breaks/3.svg]]
</a></p>

## <code><ins>cloneElement</ins>(</code><sub><br/>&nbsp;&nbsp;`vnode: !VNode,`<br/>&nbsp;&nbsp;`props=: PreactProps,`<br/>&nbsp;&nbsp;`...args: AcceptedChild|Array<AcceptedChild>,`<br/></sub><code>): <i>!VNode</i></code>
Clones the given VNode, optionally adding attributes/props and replacing its children.

 - <kbd><strong>vnode*</strong></kbd> <em><code><a href="VNode#type-vnode" title="Virtual DOM Node.">!VNode</a></code></em>: The virtual DOM element to clone.
 - <kbd>props</kbd> <em><code>[PreactProps](#type-preactprops)</code></em> (optional): Attributes/props to add when cloning.
 - <kbd>...args</kbd> <em><code>(<a href="#type-acceptedchild" title="A child node that can be passed to some methods.">AcceptedChild</a> \| Array&lt;<a href="#type-acceptedchild" title="A child node that can be passed to some methods.">AcceptedChild</a>&gt;)</code></em> (optional): Any additional arguments will be used as replacement children.

<p align="center"><a href="#table-of-contents">
  [[/.documentary/section-breaks/4.svg]]
</a></p>

## <code><ins>createRef</ins>(): <i>!Object</i></code>
Just returns an object...?

<p align="center"><a href="#table-of-contents">
  [[/.documentary/section-breaks/5.svg]]
</a></p>

## <code><ins>render</ins>(</code><sub><br/>&nbsp;&nbsp;`vnode: !VNode,`<br/>&nbsp;&nbsp;`parent: Element,`<br/>&nbsp;&nbsp;`merge=: Element,`<br/></sub><code>): <i>void</i></code>
Render JSX into a `parent` Element.

 - <kbd><strong>vnode*</strong></kbd> <em><code><a href="VNode#type-vnode" title="Virtual DOM Node.">!VNode</a></code></em>: A (JSX) VNode to render.
 - <kbd><strong>parent*</strong></kbd> <em>`Element`</em>: DOM element to render into.
 - <kbd>merge</kbd> <em>`Element`</em> (optional): Attempt to re-use an existing DOM tree rooted at `merge`.

<p align="center"><a href="#table-of-contents">
  [[/.documentary/section-breaks/6.svg]]
</a></p>

## <code><ins>rerender</ins>(): <i>void</i></code>
Rerenders all rendered elements.
