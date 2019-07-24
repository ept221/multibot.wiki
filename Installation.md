### Installation

First, open a terminal and create a catkin workspace by running the following:
```bash
mkdir -p catkin_ws/src
cd catkin_ws/src
catkin_init_workspace
```
We named our workspace `catkin_ws`, but this choice was arbitrary. Next clone the multibot repository:
```bash
git clone https://github.com/ept221/multibot.git
```

Then move up a directory and build the package:
```bash
cd ..
catkin_make
```
Next, add this line to your `.bashrc` file in your home directory to source the package.
```bash
source ~/catkin_ws/devel/setup.bash
```
Finally, restart your terminal and you should be ready to go.