# About react-pointer-gesture

`react-pointer-gesture` is a React [higher order component](https://reactjs.org/docs/higher-order-components.html) (HOC) that recognizes pan, tap, swipe, rotate, and other gestures made with pointers, such as fingers, styluses, or a mouse. It allows you to add gesture event handling to your React application by wrapping user interface components in an instance of this Gesture component. For example, this code creates a draggable circle:

    <Gesture onPan={this.pan}>
        <svg viewBox="0, 0, 500, 500" style={{ touchAction: "none" }}>
          <g id="g" style={{ transform: `translate(${this.state.tx}px, ${this.state.ty}px)` }}>
            <circle id="circle" cx="50" cy="50" r="40" stroke="green" strokeWidth="4" fill="red" key="circle" />
          </g>
        </svg>
     </Gesture>




