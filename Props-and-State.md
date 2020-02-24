React form elements maintain internal state. React children are stateful child elements, so the state of inputs must be managed, this is done by creating a parent component (form-container), which passes the any necessary state using props, with each input has a onChange event. 

Props are arbitrary inputs that components accepts. like in JSX, the props are HTML like attributes, which are equivalent to function params. Props is the name of the object passed into a component constructor. Props can be functions or data.

One way data flow, the state can be passed from the parent to child component through the use of props. which enforces the one way data flow, which means the state can be passed down the component tree (not up). 