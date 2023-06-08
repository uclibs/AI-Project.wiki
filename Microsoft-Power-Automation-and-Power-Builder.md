AI Projects can leverage PowerAutomation from Microsoft to determine the Title, Author, and Date of works submitted.

Power Automate ([https://powerautomate.microsoft.com/](https://powerautomate.microsoft.com/)) requires credits that can be requested from UC DTS.  
AI Builder  

1. AI Models
The first step is to create a model.  Microsoft provides various templates to start with model creation.

<img width="1270" alt="Screen Shot 2023-06-08 at 12 23 37 PM" src="https://github.com/uclibs/AI-Project/assets/5084562/8f36fa4f-febb-49f6-8bfb-8a39d116b3cd">

For our Model, I chose Document Processing, since we want to extract meta-data from the document.

<img width="1280" alt="Screen Shot 2023-06-08 at 12 26 18 PM" src="https://github.com/uclibs/AI-Project/assets/5084562/35037385-6a33-46c6-bac6-ab5da3d95489">

2. Training Document and Identifying information to Extract
The second step is to to define a training corpus.  I chose 10 ETD pdfs since each PDF has a title page with a structured layout for Title, Author, and Date of works.  For each document it is required that you draw a box around a field and label it.

<img width="479" alt="Screen Shot 2023-06-08 at 12 27 18 PM" src="https://github.com/uclibs/AI-Project/assets/5084562/eafd1ac0-9d43-4d2e-b856-a3ca02850ec1">

Once you have trained your Model, you can do a quick test.  

3. My Flows and Cloud Flows. 
The third step is to create a workflow that will use our model when triggered.  I chose to Manually trigger a workflow.  These workflows are useful in that they completely integrate with all of the Microsoft products.  

<img width="503" alt="Screen Shot 2023-06-08 at 12 34 19 PM" src="https://github.com/uclibs/AI-Project/assets/5084562/f0b0f9f1-cc29-4480-87e9-5331bd83dcbf">

This Flows can be RUN using our Model to scan the documents, extract the meta-data, and send an e-mail.

4. Flow Checker Feedback Flows 
I still need to do more research on Feedback Flows and how to help the model learn after each run.

Here is an article on how to use form processing to extract data from documents triggered manually.

How to : https://learn.microsoft.com/en-us/microsoft-365/community/machine-learning-and-managed-metadata