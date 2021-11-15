# Day 1

The first day we had a presentation about svg's. How are these files made up of and how do they work. The first assignment was to create your own svg and try to use keyframes to manipulate and animate the svg. I first started to work in React because later on this course we had to learn that anyway. The installation went quite easy for me luckily.

Here is a piece of my code:

import './App.css';

function App() {
  return (
    <div className="App">
      <svg xmlns="http://www.w3.org/2000/svg">
        <circle cx="50" cy="50" r="50" fill="blue"/>
      </svg>
    </div>
  );
}

export default App;