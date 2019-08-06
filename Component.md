_Component_ is a class that allows to implement advanced rendering operations, such as lifecycle methods.

__<a name="type-component">`Component`</a>__: A base class that is usually subclassed to create stateful _Preact_ components.
<table>
 <thead><tr>
  <th>Name</th>
  <th>Type &amp; Description</th>
 </tr></thead>
 <tr>
  <td rowSpan="3" align="center"><kbd>static</kbd> defaultProps</td>
  <td><em>!Object</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>Properties that will be assigned upon construction of the component.</td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><kbd>static</kbd> getDerivedStateFromProps</td>
  <td><em>(props: !Object, state: !Object) => Object</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>The function to compute the state from properties.</td>
 </tr>
 <tr>
  <td rowSpan="3" align="center">_disable<br>__x</td>
  <td><em>boolean</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>Turns off stateful re-rendering.</td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>context*</strong></td>
  <td><em>!Object</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>The context.</td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>props*</strong></td>
  <td><em>!Object</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>The properties.</td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>state*</strong></td>
  <td><em>!Object</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>The state.</td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>setState*</strong></td>
  <td><em>(state: !Object, callback?: function(): void) => void</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td></td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>forceUpdate*</strong></td>
  <td><em>(callback?: function(): void) => void</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td></td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>render*</strong></td>
  <td><em>(props?: !Object, state?: !Object, context?: !Object) => <a href="VNode#type-vnode" title="Virtual DOM Node.">VNode</a></em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>The <code>render()</code> function is required for all components. It can inspect the props and state of the component, and should return a <em>Preact</em> element or <code>null</code>.</td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>componentWillMount*</strong></td>
  <td><em>() => void</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>Called before the component gets mounted to the DOM.</td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>componentDidMount*</strong></td>
  <td><em>() => void</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>Called after the component gets mounted to the DOM.</td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>componentWillUnmount*</strong></td>
  <td><em>() => void</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>Called prior to removal from the DOM.</td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>getChildContext*</strong></td>
  <td><em>() => Object</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td></td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>componentWillReceiveProps*</strong></td>
  <td><em>(nextProps?: !Object, nextContext?: !Object) => void</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>Called before new props get accepted.</td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>shouldComponentUpdate*</strong></td>
  <td><em>(nextProps?: !Object, nextState?: !Object, nextContext?: !Object) => boolean</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>Called before <code>render()</code>. Should return <code>false</code> to skip render.</td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>componentWillUpdate*</strong></td>
  <td><em>(nextProps?: !Object, nextState?: !Object, nextContext?: !Object) => void</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>Called before <code>render()</code>.</td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>componentDidUpdate*</strong></td>
  <td><em>(prevProps?: !Object, prevState?: !Object, prevContext?: !Object) => void</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>Called after <code>render()</code>.</td>
 </tr>
</table>