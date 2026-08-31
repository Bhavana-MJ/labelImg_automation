# 🦅 LabelImg: Multi-Object Annotation Edition
This customized version of LabelImg includes a specialized workflow designed for efficiently annotating large datasets containing multiple **Drones** and **Birds** without repeatedly clicking the UI.
## 🚀 Simple Steps to Run the Application
To run this customized application from the source code on your local machine:
```bash
# 1. Install the required Python packages
pip3 install pyqt5 lxml
    
# 2. Compile the UI resources (Only needed once)
make qt5py3
# Note: If your system doesn't have `make`, run: pyrcc5 -o libs/resources.py resources.qrc
    
# 3. Launch the application
python3 labelImg.py

🧠 Feature Flowchart & Usage
To use the new features, open LabelImg and click View -> Multi-Object Annotation Mode from the top menu.

The Workflow:

Open Image ➔ RectBox drawing is automatically enabled. Default class is DRONE.
Draw Objects ➔ Draw as many boxes as you need. They will automatically be labeled as the active class.
Switch Classes ➔ Press B to switch to BIRD. Press D to switch back to DRONE.
Finish ➔ Press SPACE to instantly Save, move to the Next Image, and reset the class back to DRONE.
⌨️ Multi-Object Shortcuts Reference
Hotkey	Action in Multi-Object Mode
D	Set active class to Drone
B	Set active class to Bird
SPACE	Finish Image: Save all annotations and open next image
Ctrl + Z	Undo: Delete the last drawn bounding box
ESC	Cancel: Cancel the box currently being drawn
(Note: When Multi-Object Mode is turned off, standard LabelImg continuous mode and default shortcuts are perfectly preserved).



Just click the copy button on the code block above, and you can paste it directly into GitHub!
