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
  key: undefined } 'Prototype:' ComponentConstructor {}
VNode {
  nodeName: [Function: FunctionalComponent],
  children: [],
  attributes: { prop: 'test' },
  key: undefined } 'Prototype:' undefined
VNode {
  nodeName: 'string-element',
  children: [],
  attributes: { prop: 'test' },
  key: undefined }
```

__<a name="type-vnode">`VNode`</a>__: Virtual DOM Node.
<table>
 <thead><tr>
  <th>Name</th>
  <th>Type &amp; Description</th>
 </tr></thead>
 <tr>
  <td rowSpan="3" align="center"><strong>nodeName*</strong></td>
  <td><em>(string | <a href="#type-componentconstructor" title="A component that extends preact.Component to set default properties. https://git.io/fjHoZ">ComponentConstructor</a> | Function)</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>The string of the DOM node to create or Component constructor to render.</td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>children*</strong></td>
  <td><em>!Array&lt;(<a href="#type-vnode" title="Virtual DOM Node.">!VNode</a> | string)&gt;</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>The children of node.</td>
 </tr>
 <tr>
  <td rowSpan="3" align="center">key</td>
  <td><em>(string | number)</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>The key used to identify this VNode in a list.</td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>attributes*</strong></td>
  <td><em>Object</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>The properties of this VNode.</td>
 </tr>
</table>


<code>function(new: <a href="Component#type-component" title="Preact component.">Component</a>)</code> __<a name="type-componentconstructor">`ComponentConstructor`</a> extends `{ defaultProps: !Object, getDerivedStateFromProps: (props: !Object, state: !Object) => !Object }`__: A component that extends preact.Component to set default properties. https://git.io/fjHoZ
<table>
 <thead><tr>
  <th>Name</th>
  <th>Type &amp; Description</th>
 </tr></thead>
 <tr>
  <td rowSpan="3" align="center"><strong>defaultProps*</strong></td>
  <td><em>*</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>props</td>
 </tr>
</table>