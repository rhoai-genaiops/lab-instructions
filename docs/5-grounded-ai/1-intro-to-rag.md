# Try RAG at the playground

RAG allows us to "ground" our answers in some information, prompting the model to answer based on that information rather than hallucinating.  

This is done by sending this extra information/context in together with the prompt, and adding extra instructions to primarily looking at that information before answering any question.  

Let's try it out!

First things first, did you know that we (RDU) has a website? Go check it out: [https://rdu-website-ai501.<CLUSTER_DOMAIN>/](https://rdu-website-ai501.<CLUSTER_DOMAIN>/)

Browse the programs in the "Academic Excellence" section, and download the syllabus for your favorite programs by clicking the "Learn More" link. Once on a program page, click "Download Program Info Sheet (PDF)" to download it! We will be asking our LLM about it ;)

1. Go to OpenShift AI Dashboard > Gen AI studio > Playground > and make sure you have <USER_NAME>-canopy selected as the project.

    ![playground](./images/playground.png)

2. Try asking a question, such as `What is the total credits in Biotechnology program in Redwood Digital University?` or something similar (for whatever course you picked).

    ![ask-question](./images/ask-question.png)

    Doesn't give a very specific or correct answer, does it? Let's try to fix that!

3. In the `Settings` panel on the right, go to the `RAG` tab, switch `RAG` on, click `Upload` and add the PDF you downloaded before from the RDU website.  

    You will get a modal asking you what chunk length and overlap you want. We will come back to what these are later, but keep them in mind as they are very important settings.  

    Keep the default chunk settings and press `Upload`.

    ![upload-doc](./images/upload-doc.png)

    Note: if it's stuck at 50% then just give it a few minutes and refresh the page. It should show up under `Uploaded files` in the `RAG` tab after the refresh.

4. Wait for the upload to finish and then try asking the same thing again. Do you get a better answer this time? You should see the response is ✨ grounded ✨ on the PDF you provided :) The little `[1]` is a citation pointing to the chunk of your document the answer came from.

    ![grounded-answer](./images/grounded-answer.png)

Now that we have seen RAG in practice, let's try to implement it into Canopy. For that, continue to RAG basics to understand how `embeddings` work.