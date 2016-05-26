1.Welcome to the ElasticSim wiki! (Author: Zhicheng Cai, Nanjing University of Science and Technology, Nanjing, China https://www.researchgate.net/profile/Zhicheng_Cai2 )

2.The ElasticSim has been developed based on CloudSim, details can be found in (http://www.cloudbus.org/cloudsim/ The CloudSim Team Melbourne, January 2012)

3.Workflow test instances can be found at the website (https://confluence.pegasus.isi.edu/display/pegasus/WorkflowGenerator).

4.Steps to use the ElasticSim or to develope new resource provisioning algorithms for workflows are as follows:

* Eclipse IDE for Java Developers (Version: Mars.1 Release (4.5.1) or later) and JavaSE 1.8 are recommended as the development platform.

* The complete project file (MyworkflowsimV1.zip https://github.com/czcnjust/ElasticSim/blob/master/MyworkflowsimV1.zip) of eclipse is provided. You can just download it and import it into your workspace directly. The dependent libraries have been included in the project folders.

* The architecture of the eclipse project.
![workspace structure](https://github.com/czcnjust/ElasticSim/blob/master/ArchitectureOfEclipseProject.jpg)

*  Run the main class 

![Main Class](https://github.com/czcnjust/ElasticSim/blob/master/MainClass.jpg)

* Click Static algorithm button and select a workflow instance file (dax file) which can be found in testinstances.zip (or generate them using a generatri at the website https://confluence.pegasus.isi.edu/display/pegasus/WorkflowGenerator).

 ![TestInstance](https://github.com/czcnjust/ElasticSim/blob/master/TestInstance.jpg)
 ![SelectWorkflowinstance](https://github.com/czcnjust/ElasticSim/blob/master/SelectWorkflowinstance.jpg)

* A workflow scheduling result

 ![GuantChart](https://github.com/czcnjust/ElasticSim/blob/master/GuantChart.jpg)

* Implementing your own resource provisioning or workflow scheduling algorithms by overiding the baseclass "BaseElasticSchedulingAlgorithm"