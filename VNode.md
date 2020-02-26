A _VNode_ is created by the `h` function. For example:

```jsx
import { render, Component } from 'preact'

class ComponentConstructor extends Component {
  get defaultProps() {
    return { fieldA: 'example' }
  }
  render({ fieldA, otherField }) {
    return (<div>
      Hello World. { fieldA } 
      { otherField }
    </div>)
  }
}

const FunctionalComponent = ({ prop }) => {
  return (<span>A message: { prop }</span>)
}

// h returns:
// - class component
const c = <ComponentConstructor otherField="test" />
console.log(c, 'Prototype:', c.nodeName.prototype)
// - stateless component
const f = <FunctionalComponent prop="test" />
console.log(f, 'Prototype:', f.nodeName.prototype)
// - string component
console.log(<string-element prop="test" />)
```
```js
VNode {
  nodeName: [Function: ComponentConstructor],
  children: [],
  attributes: { otherField: 'test' },
  key: undefined
} Prototype: ComponentConstructor {}
VNode {
  nodeName: [Function: FunctionalComponent],
  children: [],
  attributes: { prop: 'test' },
  key: undefined
} Prototype: undefined
VNode {
  nodeName: 'string-element',
  children: [],
  attributes: { prop: 'test' },
  key: undefined
}
```

__<a name="type-vnode">`VNode`</a>__: Virtual DOM Node.
<table>
 <thead><tr>
  <th>Name</th>
  <th>Type &amp; Description</th>
 </tr></thead>
 <tr>
  <td rowSpan="3" align="center"><ins>constructor</ins></td>
  <td><em>new () => <a href="#type-vnode" title="Virtual DOM Node.">VNode</a></em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   Constructor method.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><ins>nodeName</ins></td>
  <td><em>(string | function(new: <a href="Component#type-component" title="A base class that is usually subclassed to create stateful _Preact_ components.">Component</a>) | Function)</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   The string of the DOM node to create or Component constructor to render.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><ins>children</ins></td>
  <td><em>!Array&lt;(<a href="#type-vnode" title="Virtual DOM Node.">VNode</a> | string | boolean | number | undefined)&gt;</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   The children of node. Can be scalar values (string, number, boolean, null, undefined, etc), more Virtual DOM elements, or infinitely nested arrays of the above.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><ins>key</ins></td>
  <td><em>(string | number)</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   The key used to identify this VNode in a list.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><ins>attributes</ins></td>
  <td><em>Object</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   The properties of this VNode.
  </td>
 </tr>
</table>