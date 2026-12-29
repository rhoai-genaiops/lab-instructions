# What are tools?

## Tool basics

You've just seen it live in the playground: the model paused, called the weather tool, and returned real data instead of guessing. But how does that actually work under the hood?

A **tool** is any service wrapped with a simple JSON interface so an LLM can interact with it — calculators, databases, ERP systems, weather APIs, you name it. The LLM acts as a **coordinator**: it decides which tool to call and how to interpret the result. The actual execution is handled by the surrounding application, runtime, or backend system, not by the model itself.

Let's dig into the mechanics:  

Go to your workbench and run through the notebook: **`experiments/8-agents/1-intro-to-tools.ipynb`**

## MCP servers

Now that you've seen how a tool works in practice, let's scale it up!

**MCP (Model Context Protocol) servers** expose a whole suite of tools through a standard protocol, so any app or agent that speaks MCP can discover and use them, like a shared toolbox instead of a single tool. The tools you just built in the notebook are **application-native tools**: their implementation is part of your app's code and your app calls them directly. With MCP, the tools' consumers are decoupled from their implementation. Where an MCP server runs is a separate choice: it can run locally as a subprocess (over stdio) or as a remote service over HTTP, which is what we'll do.

Redwood Digital University already has a calendar system that students and professors use every day to keep track of lectures, labs and office hours. It would be great if Canopy could work with it too: check a student's schedule, find a free slot, book a meeting with a professor... For that, the calendar needs an MCP server.

The good news: University IT, who run the calendar system, have already built one and published it in the **MCP catalog** of OpenShift AI, the place where teams share MCP servers so others can deploy them with a few clicks. So University IT owns the MCP server (they know their API best), and we, the Canopy team, deploy our own instance of it next to our app and integrate it.

### Deploy the calendar system

First, let's get the calendar system itself (the calendar API and its website) running in our experimentation environment.

1. Go to the OpenShift Console -> `Ecosystem` -> `Helm` (in your `<USER_NAME>-canopy` project) and click `Create` -> `Helm release`.

    ![helm-release.png](./images/helm-release.png)


2. Tick `Canopy Helm Charts` under `Chart Repositories` and then click on `Canopy Mcp Calendar`:

    ![helm-calender.png](./images/helm-calender.png)

3. You don't need to change anything here so just click `Create` right away. The chart deploys the calendar API and its website; the MCP server we'll deploy from the MCP catalog in a minute.

    ![helm-calender-2.png](./images/helm-calender-2.png)

4. After everything has been deployed, you can access the [Calendar website](https://canopy-mcp-calendar-frontend-<USER_NAME>-canopy.<CLUSTER_DOMAIN>), go see what it looks like by clicking the little arrow when the circles are all blue 🔵

    ![helm-calender-3.png](./images/helm-calender-3.png)

    You should see something like this:

    ![calender-app.png](./images/calender-app.png)

### Deploy the calendar MCP server from the MCP catalog

1. Go to the OpenShift AI dashboard and open `AI hub` > `MCP servers` in the left menu. On the **Catalog** tab you'll find the MCP servers published by Red Hat, partners, the community, and our own university. Type `Redwood` in the search box to find the university's server.

    ![mcp-catalog.png](./images/mcp-catalog.png)

2. Click on **edu.redwood/calendar-mcp-server**. Take a moment to look around: the details page lists the tools the server exposes (`get_upcoming_events`, `get_events_by_date`, `create_event`...), which ones only read and which ones change data, the image, and the configuration the server needs.

    ![mcp-catalog-details.png](./images/mcp-catalog-details.png)

3. Click **Deploy MCP server** and fill in the form:

    - **Deployment name:** `canopy-calendar-mcp-server`
    - **Project:** `<USER_NAME>-canopy`
    - **YAML configuration:** the catalog prefilled the port and the path. Add the two environment variables the server needs: where the calendar API is (the Service of the calendar system you just deployed), and which transports to serve (`both` = Streamable HTTP on `/mcp` and SSE on `/sse`):

        ```yaml
        config:
          port: 8080
          path: /mcp
          env:
            - name: CALENDAR_API_BASE_URL
              value: http://canopy-mcp-calendar-api:8000
            - name: MCP_TRANSPORT
              value: both
        ```

    It should look like this:

    ![mcp-deploy.png](./images/mcp-deploy.png)

    ..and hit **Deploy**.

4. You land on the **Deployments** tab with your `<USER_NAME>-canopy` project selected. After a few seconds your calendar MCP server shows up as **Available**. Behind the scenes, OpenShift AI's MCP lifecycle operator created the Deployment and the Service for you, and even did an MCP handshake with the server to make sure it really speaks MCP 🤝

    ![mcp-deployed.png](./images/mcp-deployed.png)

    Your MCP server is now reachable inside your project at `http://canopy-calendar-mcp-server:8080`.

5. Go to your workbench and open up the notebook **`experiments/8-agents/2-mcp-servers.ipynb`** to see how to use the MCP server and its tools. When you are done, come back here for more!

Now that you know what tools are, how they work, and how to use them, let's see how we can create even more powerful agents.
