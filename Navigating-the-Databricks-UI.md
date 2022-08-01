# Navigating the Databricks UI

### Databricks Personas

<img width="281" alt="image" src="https://user-images.githubusercontent.com/86425524/181791176-4f103672-58f7-4bdd-b599-d9048c463f7a.png">

The sidebar's contents are determined by the **persona** you have selected. This workshop will use the **Data Science & Engineering persona**, so make sure you've got the correct one selected to follow along.

## Creating a Notebook

<img width="398" alt="image" src="https://user-images.githubusercontent.com/86425524/181791465-d113fcb8-45dd-42b9-8d04-5543b9cd8c65.png">
<img width="498" alt="image" src="https://user-images.githubusercontent.com/86425524/181791481-bbebebd7-381c-4402-bbe2-d4f401ef7cdd.png">

To create a notebook, all that you need is to give it a name, select the language, and select the cluster that the notebook's commands will run against. We have already set up a shared cluster for the workshop, but if you work in Databricks outside of the workshop, you'll have to create your own cluster and select it.

## Creating a Cluster (Already Done for You)

When creating a cluster there are many configuration options to consider. **Although you won't have the permission to create a cluster in the workshop workspace, you should know the basics of cluster creation both for additional context and future Databricks usage.**

Important configuration options to discuss are cluster mode, scaling/node type options, and authentication options.

#### Cluster Mode

<img width="413" alt="image" src="https://user-images.githubusercontent.com/86425524/181791588-72968049-efcd-46f9-8c98-a378e23d30e1.png">

Choosing the right **cluster mode** can affect both the performance of your jobs and the cost of your work. Cluster mode can be **Standard, High Concurrency, or Single Node**. Standard is recommended for a single user. High concurrency is ideal for a shared cloud resource with more complex management. Single Node clusters run a single driver node which runs all the Spark jobs. Single Node clusters should be avoided for anything more than lightweight exploratory analysis or workloads that are specifically single-node oriented. 

#### Autoscaling

<img width="352" alt="image" src="https://user-images.githubusercontent.com/86425524/181791630-c4a4d5c3-4874-4d32-8f18-2a0a128ba23d.png">

Enabling **autoscaling** and setting an inactivity threshold on your cluster will help keep costs low. Autoscaling will resize the cluster automatically based on the workload, which will keep simple jobs simple, and only raise costs when needed. It may however, be slower than having a fixed size if you know your workload, as it will take time for the need to be recognized and the resources to be provisioned. Terminating your cluster after inactivity will make sure you aren't being billed for unused time.

#### Cluster Sizing

<img width="608" alt="image" src="https://user-images.githubusercontent.com/86425524/181791652-211758b6-5f8b-477d-9147-96267fa74fcb.png">

Worker number and types are important for cost and performance, but certain workloads have different optimal configurations. For example, if you're running a complex job that requires large data be read in and passed around between workers, you may benefit from having fewer workers so that less shuffles are required and instead scale through memory and cores on each cluster. Read more about cluster size configuration [here](https://docs.databricks.com/clusters/cluster-config-best-practices.html#cluster-sizing-considerations).

## Using a Databricks Notebook

A Databricks notebook is a way to quickly run spark commands. Its interactivity makes it great for analysis and development work. Your notebook will automatically save your work and your outputs.

### Attaching to a Cluster

<img width="556" alt="image" src="https://user-images.githubusercontent.com/86425524/181791675-0354291a-2843-43f6-bc8c-b15ab19d00f7.png">

Databricks notebooks will run your code on the cluster the notebook is **attached** to. Make sure you have a cluster defined and that the notebook is attached to it before you try to run your code. Cluster attachment is shown in the toolbar at the top of the notebook.

### File and Format Options

<img width="484" alt="image" src="https://user-images.githubusercontent.com/86425524/181793482-5840420d-23f2-435e-8dc3-4b57abd203bf.png">

Next to the cluster attachment, you can see the typical file tools in the toolbar. Use the file tab to manage the file by renaming, exporting, or creating a new notebook. The view tab gives options for the format and organization of your notebook. You can use the view tab to toggle line numbers, cell numbers, code/results visibility, and even dark theme.

<img width="418" alt="image" src="https://user-images.githubusercontent.com/86425524/181793587-36b02666-607b-45d7-9676-706b508435c0.png">

Databricks also provides a powerful revision history capability, which allows you to restore your notebook to previous versions or see who made changes to a notebook. 


### Basic Usage

Once your notebook is attached to a cluster, you can run code and spark commands in the cells of the notebook. Each cell can be run individually but uses the same runtime, sharing variables and available packages.

<img width="689" alt="image" src="https://user-images.githubusercontent.com/86425524/181791693-e45766a2-99b1-4aca-bd8c-5cf290709318.png">

Simply type code and run by either clicking the Run button in the top right corner of the cell or by pressing Ctrl + Enter or Shift + Enter. You can select the language of your code in the top right of the cell.

Cells can be added, deleted, and moved. To add a new cell, mouse over the space above or a below an existing cell and click the plus sign. To delete a cell, click the X in the cell action menu found in the top right. To move a cell, use the drop down option in the cell action menu.

For more keyboard shortcuts, you can click the keyboard icon at the top right of the notebook.

### Markdown Cells

Another important organizational tool for your notebooks is Markdown cells. Markdown is a markup language that allows you to easily format text, tables, and lists.

<img width="204" alt="image" src="https://user-images.githubusercontent.com/86425524/181791724-f0c0b495-4715-4e11-97f9-6eb3a3d5edd3.png">

In the cell action menu in the top right of the cell, you can change the language of the cell to Markdown. Alternatively, you can simply start any cell with %md and the following lines will be interpreted as markdown. Any text in a markdown cell will be interpreted as markdown and formatted when the cell is run. You can use this to use notebooks in presentations (like we are!), to document code, or just to keep yourself organized. 

<img width="600" alt="image" src="https://user-images.githubusercontent.com/86425524/181791741-b70f6df9-5408-4275-881f-fc4d5b8bae21.png">
<img width="596" alt="image" src="https://user-images.githubusercontent.com/86425524/181791757-81f05e92-64ed-435b-8e30-5e2930b76276.png">

