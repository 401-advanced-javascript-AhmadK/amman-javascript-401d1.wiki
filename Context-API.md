Contex is a mean of passing state down the component tree using a providers/consumer relationship, the providers can make its state available, and methods to alter it. at the lower levels, any component can be consumers and receive this.state from context. 

in class style, you can attach to context by, wrapping your component by a function to get the context object itself, or statically declaring a connection to the context provider and then use this.context to connect state from the context provider.

when working with functional component you just use the useContext() hook, as simple as that, which returns and provides access to the context. 