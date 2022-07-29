# Databricks Community Edition

Wanna use Databricks outside of this workshop? You can use Databricks for free with Databricks Community Edition! This guide will walk you through how to set up your account, upload material from this workshop, and set up your cluster. 

#### Step 1: Set up your CE account

##### Form
You can create a free Databricks Community Edition account by clicking [Sign Up](https://databricks.com/try-databricks) and filling out the form:

![](https://github.com/CaitlinCasar/NUIT_Workshop_2022/raw/main/assets/img/community_edition/dbx_comm_signup.png)


##### Bypass the payment prompts 
 Click on the orange `Get Started for Free` button at the bottom of the form to navigate to the page below. Click on the gray link at the bottom of the screen to go straight to the Community Edition page and bypass the prompts for entering your payment info - you do not need to enter any credit card info to use the free Community Edition! You can log into your new account [here](https://community.cloud.databricks.com/login.html).


![](https://github.com/CaitlinCasar/NUIT_Workshop_2022/raw/main/assets/img/community_edition/get_started.png)


#### Step 2: Set up your cluster 
Click on the `Compute` tab on the left panel, then click the blue `Create Cluster` box.

![](https://github.com/CaitlinCasar/NUIT_Workshop_2022/raw/main/assets/img/community_edition/create_cluster.png)

Name your cluster, as in "my_cluster" shown in this example. Then click on the blue `Create Cluster` box.

![](https://github.com/CaitlinCasar/NUIT_Workshop_2022/raw/main/assets/img/community_edition/my_cluster.png)

#### Step 3: Upload workshop materials to your workspace

##### Clone the materials
First, clone this repo to download the workshop materials locally. 

`git clone https://github.com/CaitlinCasar/NUIT_Workshop_2022.git`

In your Databricks UI, click on the Workspace tab on the left panel and create a directory, as in "my_folder" shown here. To do this, right-click and select `folder` from the dropdown menu. 

![](https://github.com/CaitlinCasar/NUIT_Workshop_2022/raw/main/assets/img/community_edition/create_workshop_dir.png)

Next, right click within your new directory and click `import` to import your notebooks. Drag and drop your notebook files into this window. 

![](https://github.com/CaitlinCasar/NUIT_Workshop_2022/raw/main/assets/img/community_edition/drop_files.png)

Click on the file tab in your notebook and select upload data. Set your preferred data path, then drag and drop parquets for each asset one asset at a time. In this example, we created a directory called `transaction_data`, and will only drag parquet files for the transaction_data dataset into this directory. 

![](https://github.com/CaitlinCasar/NUIT_Workshop_2022/raw/main/assets/img/community_edition/upload_data.png)

Finally, attach your notebook to your cluster and you should be ready to run some code! 

![](https://github.com/CaitlinCasar/NUIT_Workshop_2022/raw/main/assets/img/community_edition/attach_cluster.png)

Note you will need to change the file paths in the notebooks you uploaded. For example, to read the transaction_data, you can use dbutils to read from the Databricks File Store (dbfs) like this:

`transaction_data_df = spark.read.parquet("dbfs:/FileStore/NUIT_Workshop/transaction_data/")`