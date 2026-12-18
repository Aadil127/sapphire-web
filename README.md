## Sapphire
### A digital logic circuit simulator

Built using [iced](https://github.com/iced-rs/iced/), the web build is packaged using [trunk](https://github.com/trunk-rs/trunk).

Try to [Launch sim](https://aadil127.github.io/sapphire-web/).


---

### Some basic shortcuts
|Actions| keys    |
|-------|---------|
|search saved circuit| ctrl + F|
|Undo| ctrl + Z|
|Redo| ctrl + Y|
|Save circuit| ctrl + S|
|Force temp file save| ctrl + shift + S|
|Duplicate selected elements| ctrl + V|
|Toggle grid lines| ctrl + L|
|Toggle grid snapping| ctrl + G|
|Zoom in| ctrl + + or ctrl + =|
|Zoom out| ctrl + -|
|Toggle sim pause(when simulator is running)| ctrl + ,|
|Step sim one Step (when simulator is paused)| ctrl + .|
|Start sim| F5|
|Stop sim| shift + F5|

---

#### To move around work space
- Holding middle mouse button and dragging.
- Holding spacebar while dragging mouse with left button pressed.

#### Actions for elements (circuits, IO pins, Wires, Labels)
- ctrl + mouse drag from element to move them.
- Right click (long press on touch device) on element to open context menu releate to that element.

#### Some notable features
- Arrange led's in grid like pattern and save it to use it as led matrix in another circuit
- save your created circuit and use it is Integrated Circuit (IC) in another circuit to create more complex circuit.
-  Open graph panel and click + and then click any IO pin to take sample of it's state in graph.
- Color picker to change color of element to your liking.
- Bus connector to combine multiple wires into one bus or divide bus into multiple wires.
