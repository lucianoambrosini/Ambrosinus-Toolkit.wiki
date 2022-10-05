### GradientGen
It is a gradient generator that allows the user to setup custom colours (at left/right of the grips), custom grip points position, linear interpolation to make the colours transition smoother, lock option prevents Gradient component from editing, sliding the single RGB value of the custom gradient and finally, by baking action you can add your own gradient directly on the canvas.

<img src="https://ambrosinus.altervista.org/blog/wp-content/uploads/2022/08/GradGen_comp.png" width="70%" height="70%">


### GradientDecod
It allows the user to deconstruct partially the gradient component (only useful info for this scope) and simplify the number of the grip points. Main output: grips count, source RGB value (from gradient that you want to simplify) and target RGB value (after simplification - you set up the number of grip points). This component easily reduces the number of grips that come from the Matlab gradient library (~33) in whatever number you prefer. About this library have a look at [this discussion on LinkedIn](https://bit.ly/3BSH2EX)

<img src="https://ambrosinus.altervista.org/blog/wp-content/uploads/2022/08/GradDecod_comp.png" width="60%" height="60%">



_Surfing the web I found valid free gradient generators, why not use them to generate captivating colour gradients?_


### Path A - HEXtoRGB
**From this site:** [https://colordesigner.io/gradient-generator](https://colordesigner.io/gradient-generator)

You can set up a custom colour and a custom number of grip points directly from your browser. The second step consists in converting HEX values to RGB so you can pass these values in GradientGen Component that easily generates your gradient as shown on the web - _WYSIWYG (What You See Is What You Get)_.

<img src="https://ambrosinus.altervista.org/blog/wp-content/uploads/2022/08/Colordesigner.png" width="60%" height="60%">

<img src="https://ambrosinus.altervista.org/blog/wp-content/uploads/2022/08/HEXtoRGB.png" width="60%" height="60%">


**Install the [GradientGen.gha](https://github.com/lucianoambrosini/Ambrosinus-Toolkit/tree/main/Display_components) file in Grasshopper Libraries folder for using the components above in your personal projects.**






### Path B - CZGradDecod
**From this site:** [https://www.colorzilla.com/gradient-editor/](https://www.colorzilla.com/gradient-editor/)

You can set up custom colours and the number of grip points easily and in a very similar way you do it with a Grasshopper component (I mean sliding the grip pints, for instance). The second step, here, is a simple Copy&Paste action of the text automatically generated from the ColorZilla web application - pay attention to set "rgb" value at the bottom of the text-box window. Paste this text into **CZGradDecod Component** and, finally, pass the RGB values and Grip positions in GradientGen Component that easily generates your gradient as shown on the web - _WYSIWYG (What You See Is What You Get)_.

<img src="https://ambrosinus.altervista.org/blog/wp-content/uploads/2022/08/ColorZilla.png" width="60%" height="60%">

<img src="https://ambrosinus.altervista.org/blog/wp-content/uploads/2022/08/CZtoRGB.png" width="60%" height="60%">


**Install the [GradientGen.gha](https://github.com/lucianoambrosini/Ambrosinus-Toolkit/tree/main/Display_components) file in Grasshopper Libraries folder for using the components above in your personal projects.**


### Dulcis in fundo! Just for Environmental Designers and Ladybug/Honeybee users ;)

_At this point, and with my own tools, I thought: I want to generate the Ladybug Gradient colours library!_

I decoded the Ladybug/Honeybee (LB/HB) code and extracted the RGB values so throughout GradientGen Component I have generated all 24 Gradients and finally added them to the Grasshopper gradient library. Now you can add LB/HB gradient simply load the **grasshopper_gradients.xml** into this folder: _**C:\Users\YourNAME\AppData\Roaming\Grasshopper**_

<img src="https://ambrosinus.altervista.org/blog/wp-content/uploads/2022/08/LB_Gradients.png" width="60%" height="60%">

<img src="https://ambrosinus.altervista.org/blog/wp-content/uploads/2022/08/LB-HB_showoff.png" width="60%" height="60%">

**Copy&Paste the [XML Gradients Libraries](https://github.com/lucianoambrosini/Ambrosinus-Toolkit/tree/main/Display_components/XML%20gradient%20library) files in the folder indicated above**