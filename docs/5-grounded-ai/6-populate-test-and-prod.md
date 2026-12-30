# ⚙️ Automating RAG with KFP Pipelines

Your document intelligence RAG system works in notebooks, but what happens when you need to process many documents? 
Manual execution doesn't scale, and RDU needs reliable, always-available intelligent document processing.

## 🔍 Introducing (Again) KFP Pipelines

Now we'll use **Kubeflow Pipelines (KFP)** to transform your experimental RAG system into a production-grade platform that can handle complex academic documents automatically and at scale.

## 🏗️ Document Intelligence RAG Pipeline Architecture

Here is the current architecture we are working with and want to automate.  
We are specifically looking to automate the top part, how new documents go into our vector database.

![Pipeline Architecture](images/rag4.png)

## Prepare the Storage Environment

1. We are going to use the existing S4 as our document storage, but we need one extra bucket for the documents. Let's update `genaiops-gitops/toolings/s4/config.yaml` as below:

   ```yaml
   ---
   chart_path: charts/s4
   buckets:
     - name: pipeline
     - name: test-results
     - name: documents # 👈 add this one
   ```

2. Let's commit this change!

   ```bash
   cd /opt/app-root/src/genaiops-gitops
   git pull
   git add .
   git commit -m  "🪣 ADD - document bucket 🪣"
   git push
   ```

3. We are going to ingest RDU's syllabus for different programs! Head to the RDU's website if you'd like to download a different syllabus or feel free to hold on to the one you had. We are going to upload it to `documents` bucket in S4.

   [🌲 Redwood Digital University website](https://rdu-website-ai501.<CLUSTER_DOMAIN>)

4. We'll upload it with **Brewet**, the community plugin you set up in Ready to Scale 201. In the OpenShift AI dashboard, go to **Community plugins** > **Brewet** > **Storage** > **Storage Browser**, select **`<USER_NAME>-toolings`** as the project and **`documents`** as the **Location**, and click **Upload**.

   ![brewet-documents](./images/brewet-documents.png)

5. Drag and drop the PDF you downloaded into the dialog (or click **Upload** to browse for it). Brewet uploads it right away: when it reaches 100%, click **Close**.

   ![brewet-upload](./images/brewet-upload.png)

   Your PDF should now be listed in the `documents` bucket:

   ![brewet-documents-uploaded](./images/brewet-documents-uploaded.png)

   ![trash-gif](https://media2.giphy.com/media/v1.Y2lkPTc5MGI3NjExaG5ia3k0bWdiNWNiMDB4cWhid20yYWc2endsdm12aHZ2aHJmdnQwZiZlcD12MV9pbnRlcm5hbF9naWZfYnlfaWQmY3Q9Zw/ytSUKYKGw054uqCHpP/giphy.gif)

6. Now that we have the documents to ingest, let's create a document ingestion pipeline to move them into our vector database!

## 🎯 Running the Document Ingestion Pipeline

Time to run yet another pipeline!

1. Clone the `backend` repo where we have RAG pipeline under `backend/rag-pipeline/kfp_pipeline.py`. 

    ```bash
    cd /opt/app-root/src/
    git clone https://<USER_NAME>:<PASSWORD>@gitea-gitea.<CLUSTER_DOMAIN>/<USER_NAME>/backend.git
    ```

   This is your document processing pipeline. It will:
   - Connects to Docling
   - Process the documents
   - Split them into chunks and embed them with the shared embedding model
   - Add the chunks to your test and prod vector databases

   Much of this processed is based on these settings/arguments you can find close to the bottom of the pipeline code, review them quick to see that we are doing the same thing as before, now just automated:

    <div class="highlight" style="background: #f7f7f7; overflow-x: auto; padding: 8px;">
    <pre><code class="language-python"> 
   arguments = {
        "s3_secret_name": "documents", 
        "s3_bucket_name": "documents",  
        "embedding_model": "all-minilm-l6-v2",
        "embedding_dimension": 384,
        "embedding_endpoint": "https://all-minilm-l6-v2-kserve-workload-svc.ai501.svc.cluster.local:8000/v1",
        "chunk_size_tokens": 512,
        "docling_service": "http://docling.ai501.svc.cluster.local:5001",
        "processing_timeout": 180,
        "milvus_uri": "http://milvus-test:19530",       # We will update these values later
        "prod_milvus_uri": "http://milvus-prod:19530",  # We will update these values later
        "vector_db_id": "docling_vector_db_genaiops",  # Milvus collection used by Canopy backend
        "test_vector_db_alias": "latest"  # Alias for the test collection
    }
   </code></pre>
   </div>

2. Let's export it to run it in our `<USER_NAME>-toolings` namespace and point it to test and prod.
   To export our pipeline, compile it by running
   ```bash
   cd /opt/app-root/src/backend/rag-pipeline
   python kfp_pipeline.py
   ```
   It should generate a file called `document-intelligence-rag.yaml` under `backend/rag-pipeline` folder. Download it to your local machine.
   

3. Go to OpenShift AI > `Projects` and enter your `<USER_NAME>-toolings` project. In there, go to the `Pipelines` tab and click `Import pipeline`.

   ![import-pipeline](images/import-pipeline.png)

4. Give the pipeline a good name, like `document-ingestion`, and upload the yaml file you just downloaded. (Lowercase letters, numbers and dashes only: the pipeline server in OpenShift AI 3.6 turns the name into a Kubernetes resource name.)

   ![imported-pipeline.png](./images/imported-pipeline.png)

5. Let's start by running it ad-hoc to make sure it works, press on `Actions` in the pipeline view and `Create run`.

   ![doc-ingest-run.png](./images/doc-ingest-run.png)

6. Give the run a name, like `Ingest biotechnology syllabus`.

   OpenShift AI 3.6 can also track pipeline runs in MLflow. Under `MLflow integration`, keep `Enable MLflow experiment tracking` ticked, choose `Create new MLflow experiment` and call it `document-ingestion` (the `Create run` button stays disabled until an experiment is set).

   ![mlflow-run-experiment](images/mlflow-run-experiment.png)

   Scroll down, there are a couple of parameters. The pipeline runs in your toolings namespace, so you need to point the Milvus values to the full addresses of your test and prod databases:

   **milvus_uri**: `http://milvus-test.<USER_NAME>-test.svc.cluster.local:19530`

   **prod_milvus_uri**: `http://milvus-prod.<USER_NAME>-prod.svc.cluster.local:19530`


   It should look something like this:

   ![milvus-uri](images/milvus-uri.png)

7.  Press `Create run` to start running the pipeline 🏃‍♀️

8.  We can monitor the progress of our pipeline in OpenShift AI.

   ![Pipeline Monitoring](images/rag9.png)

   The run should take about 5-6 minutes to finish.

9.  For the curious ones, click on one of the steps to access information about inputs, outputs, and logs:

   ![Pipeline Monitoring](images/rag10.png)

10. After this is done you will see a new collection in Attu, check it out: 
   ```
   https://milvus-test-attu-<USER_NAME>-test.<CLUSTER_DOMAIN>
   ```

   ![attu-new-collections.png](./images/attu-new-collections.png)

### What You've Built

🎉 **Congratulations!** You now have a production-ready document processing pipeline that we can use to ingest documents into our test and production databases at scale.

Continue to the next section to enable our RAG feature inside our application! 🚀 
