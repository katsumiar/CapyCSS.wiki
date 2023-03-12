# CapyCSS
CapyCSS is a visual scripting tool for C# that enables node-based programming. By importing DLLs, creating scripts can be easily achieved.

This Wiki provides information on how to use CapyCSS and its features. Specifically, the following pages are available:

* Getting Started with CapyCSS
* Creating Scripts
* Script execution flow
* Converts to C# programs
* Text area

Let's use CapyCSS to easily create scripts!

# Getting Started with CapyCSS
To begin using CapyCSS, download and extract the CapyCSS.zip file and run the CapyCSS.exe application. From there, select "New Project" to create a new project.

![image](https://user-images.githubusercontent.com/63950487/224485119-eb44ab20-6fbe-489d-9855-8f80a137ecf0.png)
![image](https://user-images.githubusercontent.com/63950487/224485347-491b5cd8-cfaf-48b0-a977-fd0938a36e95.png)

To import a DLL file, select "Import DLL". As an example, we downloaded and imported the Math.NET package.

![image](https://user-images.githubusercontent.com/63950487/224486139-cb359b9b-9b1f-4f78-b978-3e86e5f87705.png)
![image](https://user-images.githubusercontent.com/63950487/224486153-15d39125-95f4-4f3c-840a-6e7e6927b582.png)

Importing a DLL alone is not enough; you must also import the namespace to prepare it for use. In this case, enter "MathNet.Numerics" into the "Namespace" field and click "Import". Then, use "Add New CBS File" to create a new script page, and in the page, press the middle mouse button to open the command window. From there, navigate to "Program" > "Import" > "namespace MathNet.Numerics" to access the namespace.

![image](https://user-images.githubusercontent.com/63950487/224488331-0a51b7ae-4d65-4d73-aaf5-63935da7d48a.png)
![image](https://user-images.githubusercontent.com/63950487/224488339-a0006613-e613-46c7-8eca-eb34108b6575.png)
![image](https://user-images.githubusercontent.com/63950487/224488349-30b8e087-eca0-48cb-aec5-40e7b5d6a1da.png)
![image](https://user-images.githubusercontent.com/63950487/224488356-6f62a281-62b4-427a-b817-ee0c99b6871b.png)

# Creating Scripts
Let's write a script to obtain the maximum value from a double-type array. We import the MathNet.Numerics.Statistics namespace, place a list-type node that contains double-type elements, create an array from that node, and connect it to MathNet.Numerics.Statistics.Maximum(double[]).

In CapyCSS, the Sequence serves as the starting point of execution. For this case, we place a ResultSequence node, connect it to its result, and execute "Run." As a result, 7 is returned.

![UsingNodes](https://user-images.githubusercontent.com/63950487/224489582-ee7783c4-033e-4002-a601-706fd4cfb94a.gif)

# Script execution flow
This script performs actions along the direction of the arrow. Specifically, it receives arguments to process a node, but if the argument is connected to another node, it processes the connected node and obtains the answer. All necessary nodes are processed in this way.

Delegate types such as Action call the connected nodes when referencing the arguments received within the node. This is because the delegate variable wraps the node call processing to call the node and return the result.
![image](https://user-images.githubusercontent.com/63950487/224516356-cfe173fb-81d5-47a7-857b-4099205b2e6a.png)
### Dummy Arguments
If arguments are passed when executing a delegate variable, the contents of the passed arguments can be referenced using a "DummyArguments" node. The script called from the delegate variable can receive the contents of the formal parameters using the "DummyArguments" node.<br>

This script outputs the contents of a list until it reaches the "end" element.
![image](https://user-images.githubusercontent.com/63950487/224526795-495ee61c-b1a5-4682-ad3b-d82be734fcd1.png)

# Converts to C# programs
By checking the "Entry Point" in the node, you can enable the "C#" tool feature. This feature converts scripts into C# programs. However, the current functionality is not very accurate. 
![image](https://user-images.githubusercontent.com/63950487/224516519-ce3a6096-8645-4a3b-a07f-b2f23a769e8d.png)

# Text area
The text area groups nodes together. Nodes that are grouped will move together with the text box when it is moved.
![TextArea](https://user-images.githubusercontent.com/63950487/224526247-3925999e-6553-4bb7-b9fc-2bae7954495b.gif)

# License
CapyCSS is open source software released under the [MIT License](https://github.com/katsumiar/CapyCSS/blob/main/LICENSE). [![MIT License](http://img.shields.io/badge/license-MIT-blue.svg?style=flat)](LICENSE)