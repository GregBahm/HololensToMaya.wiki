# What it is
Run the app with the hololens on. Then later, you can import all the motion of that hololens to Maya. 
# Why?
My friend Andy wanted it and it only took like 5 seconds to write. Maybe you'll find it useful too.
# How does it work?
1. Run the Unity project on the hololens, either as a standalone application or through Unity's holographic remoter.
2. Run the HololensToMaya.py script in Maya.
3. In the dialog box, select your log file. 

If you're running the standalone app, you can get your log file by doing the following.
1. Type your Hololens IP into a web browser and sign in.
2. Go to File Explorer.
3. Go to User Files\LocalAppData\HololensToMaya_1.0.0.0_x86__pzq3xp76mxafg\TempState\
4. Download UnityPlayer.log somewhere.
5. A box will appear with all the position and rotation animation applied to it. Have fun!

If you're running with the Holographic remoter, do the following.
1. Click on the Console tab.
2. In the upper right corner, click and open the dropdown menu
3. Click "Open Editor Log"
4. Save it somewhere.