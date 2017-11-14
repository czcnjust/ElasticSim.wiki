ElasticSim is extended by adding the support for Spot instance modeling such as Stochastic Spot price simulation and out-of-bid events generation.
The code can be found at the website 

Introduction:
A Graphical User Interface (GUI) is developed for ElasticSim to support the development of new scheduling algorithms.
Each tab shows the VM provisioning and scheduling results of an algorithm.
Each row of the tab displays states of a VM.
The pale blue background rectangle of each row represents the rented time intervals of the VM.
When the VM is a Spot VM and is out-of-bid, the background of the rectangle is changed to dark red and unfinished tasks on the VM is labeled with "Fail" text.
The name of replicate tasks contains "R***", e.g., "ID00097" is the original task and "ID00097\_R4151" is a replicate of the original task.
Through the GUI, the results of designed algorithms can be checked directly to find advantages or disadvantages of proposed scheduling algorithms intuitively.

![](https://github.com/czcnjust/ElasticSim/blob/master/ElasticSimSupportingSpot.jpg)