ElasticSim is extended by adding the support for Spot instance modeling such as Stochastic Spot price simulation and out-of-bid events generation.


# Introduction:
A Graphical User Interface (GUI) is developed for ElasticSim to support the development of new scheduling algorithms.
Each tab shows the VM provisioning and scheduling results of an algorithm.
Each row of the tab displays states of a VM.
The pale blue background rectangle of each row represents the rented time intervals of the VM.
When the VM is a Spot VM and is out-of-bid, the background of the rectangle is changed to dark red and unfinished tasks on the VM is labeled with "Fail" text.
The name of replicate tasks contains "R***", e.g., "ID00097" is the original task and "ID00097\_R4151" is a replicate of the original task.
Through the GUI, the results of designed algorithms can be checked directly to find advantages or disadvantages of proposed scheduling algorithms intuitively.

![](https://github.com/czcnjust/ElasticSim/blob/master/ElasticSimSupportingSpot.jpg)
# Sourcecode 
(The code can be found at the website )
The ElasticSim mainly consists of Cloud resource layer, workflow modeling layer and Scheduling layer.
For supporting running tasks on Spot instances, several new classes are added (such as the classes "SpotVM", "SpotVMconfig" and "SpotPricingModel") and some existing classes are modified (such as the classes "ElasticWorkflowScheduler" and "IntervalPricingDataCenter").

* SpotVM
 this class model a Spot VM instance with interval based pricing model which is extended from the base class "IntervalPricingVM".This class consists of a SpotPricingModel object, a SpotVMconfig object and a bid.
+SpotPricingModel: this class stores the start renting time of a Spot VM, the price data of each minutes during period from the start renting time to the maximum simulation time.
This class calculates the out-of-bit event time when it is initialized according to future Spot prices and the bid.
When the  Spot VM is destroyed, this class is used to calculate the rental cost of this Spot instance.
If the Spot VM is withdrawn by the out-of-bit event, the last partial interval is not charged.
If the Spot VM is released by the user, the last partial interval is charged.
* SpotVMconfig
this class stores the configuration of a Spot VM type and all the historical Spot prices.
Historical Spot prices are stored in different Json files and new price files of different times can be added easily.
IntervalPricingDataCenter: this class is modified to be able to provide On-demand and Spot virtual machines simultaneously.
Whenever a Spot VM is created, the VM\_OUT\_OF\_BID\_EVENT is set according to the out-of-bid event time determined by the SpotPricingModel object.
When the out-of-bid event time arrive, the VM\_OUT\_OF\_BID\_EVENT event is send to ElasticWorkflowScheduler and the Spot VM is destroyed.
* ElasticWorkflowScheduler
 this class rents Spot and On-demand VMs elastically to support the running of workflows.
The original version do not support the renting of Spot VMs.
Therefore, this class is modified by adding the processing functions for VM\_OUT\_OF\_BID\_EVENT events.
When the VM\_OUT\_OF\_BID\_EVENT events are received, the tasks assigned to the failed VM need to be retried according to the scheduling algorithms.
* BaseElasticSchedulingAlgorithm
 ElasticWorkflowScheduler needs a resource provisioning and task scheduling algorithm.
 BaseElasticSchedulingAlgorithm is a base class of scheduling algorithms which have some basic methods and abstract event processing methods.
 Researchers can implement new scheduling algorithms based on this base class easily.
