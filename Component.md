_Component_ is a class that allows to implement advanced rendering operations, such as lifecycle methods.

__<a name="type-component">`Component`</a>__: A base class that is usually subclassed to create stateful _Preact_ components.
<table>
 <thead><tr>
  <th>Name</th>
  <th>Type &amp; Description</th>
 </tr></thead>
 <tr>
  <td rowSpan="3" align="center"><ins>constructor</ins></td>
  <td><em>new (props?: !Object, context?: !Object) => <a href="#type-component" title="A base class that is usually subclassed to create stateful _Preact_ components.">Component</a></em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   Constructor method.<br/>
   <kbd>props</kbd> <em><code>!Object</code></em> (optional): The initial component props.<br/>
   <kbd>context</kbd> <em><code>!Object</code></em> (optional): The initial context from parent components' getChildContext.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><kbd>static</kbd> <ins>defaultProps</ins></td>
  <td><em>!Object</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   Properties that will be assigned upon construction of the component.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><kbd>static</kbd> <ins>getDerivedStateFromProps</ins></td>
  <td><em>(props: !Object, state: !Object) => !Object</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   The function to compute the state from properties.<br/>
   <kbd><strong>props*</strong></kbd> <em><code>!Object</code></em>: Component properties.<br/>
   <kbd><strong>state*</strong></kbd> <em><code>!Object</code></em>: Component plain state.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><ins>_disable</ins><br><ins>__x</ins><sup><em>alias</em></sup></td>
  <td><em>boolean</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   Turns off stateful re-rendering.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><ins>context</ins></td>
  <td><em>!Object</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   The context.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><ins>props</ins></td>
  <td><em>!Object</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   The properties.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><ins>state</ins></td>
  <td><em>!Object</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   The state.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><ins>setState</ins></td>
  <td><em>(state: !Object, callback?: function(): void) => ?</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   <kbd><strong>state*</strong></kbd> <em><code>!Object</code></em>: The state.<br/>
   <kbd>callback</kbd> <em><code>function(): void</code></em> (optional): The callback after completion.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><ins>forceUpdate</ins></td>
  <td><em>(callback?: function(): void) => ?</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   <kbd>callback</kbd> <em><code>function(): void</code></em> (optional): The callback after completion.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><ins>render</ins></td>
  <td><em>(props?: !Object, state?: !Object, context?: !Object) => <a href="VNode#type-vnode" title="Virtual DOM Node.">VNode</a></em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   The <code>render()</code> function is required for all components. It can inspect the props and state of the component, and should return a <em>Preact</em> element or <code>null</code>.<br/>
   <kbd>props</kbd> <em><code>!Object</code></em> (optional): Component properties.<br/>
   <kbd>state</kbd> <em><code>!Object</code></em> (optional): Component state.<br/>
   <kbd>context</kbd> <em><code>!Object</code></em> (optional): Component context.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><ins>componentWillMount</ins></td>
  <td><em>() => ?</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   Called before the component gets mounted to the DOM.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><ins>componentDidMount</ins></td>
  <td><em>() => ?</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   Called after the component gets mounted to the DOM.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><ins>componentWillUnmount</ins></td>
  <td><em>() => ?</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   Called prior to removal from the DOM.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><ins>getChildContext</ins></td>
  <td><em>() => !Object</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td></td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><ins>componentWillReceiveProps</ins></td>
  <td><em>(nextProps?: !Object, nextContext?: !Object) => ?</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   Called before new props get accepted.<br/>
   <kbd>nextProps</kbd> <em><code>!Object</code></em> (optional): New properties.<br/>
   <kbd>nextContext</kbd> <em><code>!Object</code></em> (optional): New context.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><ins>shouldComponentUpdate</ins></td>
  <td><em>(nextProps?: !Object, nextState?: !Object, nextContext?: !Object) => boolean</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   Called before <code>render()</code>. Should return <code>false</code> to skip render.<br/>
   <kbd>nextProps</kbd> <em><code>!Object</code></em> (optional): New properties.<br/>
   <kbd>nextState</kbd> <em><code>!Object</code></em> (optional): New state.<br/>
   <kbd>nextContext</kbd> <em><code>!Object</code></em> (optional): New context.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><ins>componentWillUpdate</ins></td>
  <td><em>(nextProps?: !Object, nextState?: !Object, nextContext?: !Object) => ?</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   Called before <code>render()</code>.<br/>
   <kbd>nextProps</kbd> <em><code>!Object</code></em> (optional): New properties.<br/>
   <kbd>nextState</kbd> <em><code>!Object</code></em> (optional): New state.<br/>
   <kbd>nextContext</kbd> <em><code>!Object</code></em> (optional): New context.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><ins>componentDidUpdate</ins></td>
  <td><em>(prevProps?: !Object, prevState?: !Object, prevContext?: !Object) => ?</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   Called after <code>render()</code>.<br/>
   <kbd>prevProps</kbd> <em><code>!Object</code></em> (optional): Previous properties.<br/>
   <kbd>prevState</kbd> <em><code>!Object</code></em> (optional): Previous state.<br/>
   <kbd>prevContext</kbd> <em><code>!Object</code></em> (optional): Previous context.
  </td>
 </tr>
</table>