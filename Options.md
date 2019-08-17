The options can be used to specify callbacks and set other features.

__<a name="type-options">`options`</a>__: Options for Preact.
<table>
 <thead><tr>
  <th>Name</th>
  <th>Type &amp; Description</th>
 </tr></thead>
 <tr>
  <td rowSpan="3" align="center">syncComponentUpdates</td>
  <td><em>boolean</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td></td>
 </tr>
 <tr>
  <td rowSpan="3" align="center">debounceRendering</td>
  <td><em>(callback: function(): void) => ?</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   <kbd><strong>callback*</strong></kbd> <em><code>function(): void</code></em>: The callback.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center">vnode</td>
  <td><em>(vnode: <a href="VNode#type-vnode" title="Virtual DOM Node.">!VNode</a>) => ?</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   <kbd><strong>vnode*</strong></kbd> <em><code><a href="VNode#type-vnode" title="Virtual DOM Node.">!VNode</a></code></em>: The VNode.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center">event</td>
  <td><em>(event: !Event) => !Event</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   <kbd><strong>event*</strong></kbd> <em><code>!Event</code></em>: The event.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center">afterMount</td>
  <td><em>(component: <a href="Component#type-component" title="A base class that is usually subclassed to create stateful _Preact_ components.">!Component</a>) => ?</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   <kbd><strong>component*</strong></kbd> <em><code><a href="Component#type-component" title="A base class that is usually subclassed to create stateful _Preact_ components.">!Component</a></code></em>: The component.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center">afterUpdate</td>
  <td><em>(component: <a href="Component#type-component" title="A base class that is usually subclassed to create stateful _Preact_ components.">!Component</a>) => ?</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   <kbd><strong>component*</strong></kbd> <em><code><a href="Component#type-component" title="A base class that is usually subclassed to create stateful _Preact_ components.">!Component</a></code></em>: The component.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center">beforeUnmount</td>
  <td><em>(component: <a href="Component#type-component" title="A base class that is usually subclassed to create stateful _Preact_ components.">!Component</a>) => ?</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   <kbd><strong>component*</strong></kbd> <em><code><a href="Component#type-component" title="A base class that is usually subclassed to create stateful _Preact_ components.">!Component</a></code></em>: The component.
  </td>
 </tr>
</table>