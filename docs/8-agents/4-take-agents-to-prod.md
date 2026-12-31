# Take Agents to Prod

Now that we have our new fresh agent, let's take it to production!  
There are a few things we want to do, such as evaluating and observing the agent, but we need to start first enabling the agentic capabilities in the backend. And actually, right before that, there is one more capability we would like to introduce.

## 🌉 Many MCP Servers, One Endpoint: MCP Gateway

Right now our agent talks to a single MCP server, and it knows that server's address. But think about all the other university applications we would like to connect Canopy: a calendar server, a library server, a grades server, a weather server... Every agent would need to know every server's address, and every team would solve routing, discovery and security on their own. 🤯

An **MCP Gateway** fixes that. It's a single endpoint that sits in front of all your MCP servers and **federates** their tools: your agent connects to the gateway once and discovers the tools of every server registered behind it. Each server's tools get a prefix, so `create_event` from the calendar server becomes `calendar_create_event`, and tools from different servers never clash. OpenShift AI's platform already ships the gateway capability, so we only need to create one for our environment and tell it which servers to federate.

Let's try it in our experimentation environment first.

1. In the OpenShift Console, go to `Ecosystem` -> `Helm` (in your `<USER_NAME>-canopy` project) -> `Create` -> `Helm release`. Tick `GenAIOps Helm Charts` and choose `Mcp Gateway`.

2. In the YAML view, register two servers: the calendar MCP server you deployed earlier, and the weather MCP server that is shared by everyone in the `ai501` namespace:

    ```yaml
    servers:
      - name: calendar
        prefix: calendar_
        service: canopy-calendar-mcp-server
        port: 8080
        path: /mcp
      - name: weather
        prefix: weather_
        service: mcp-weather
        namespace: ai501
        port: 80
        path: /mcp
    ```

    ..and hit **Create**. Within a minute you'll see two new pods in the Topology view: the gateway itself (Envoy) and the broker that keeps the federated tool list.

3. Go back to your workbench and open **`experiments/8-agents/5-mcp-gateway.ipynb`**. You'll point a LangGraph agent at the gateway, and it will discover the calendar and the weather tools through a single endpoint 🌦️

Adding a new MCP server to the agent is now just another entry in this list.

The gateway only federates **MCP servers**. The student assistant's own tools, `search_knowledge_base` and `find_professors_by_expertise`, are application-native tools: they're part of the backend's code, next to Canopy's own knowledge base, and don't go through the gateway. The agent simply gets both: its application-native tools plus whatever the gateway federates.

Let's take all of this to the test environment!

## Deploy the Agent through GitOps

1. Let's update our Canopy backend so it can use the agent feature. Go to your workbench and open the file `genaiops-gitops/canopy/test/backend/config.yaml`

2. Edit the file to contain the `student-assistant` feature flag. Feel free to change the prompt, this is the system prompt just like before.

    ```yaml
    ---
    repo_url: https://gitea-gitea.<CLUSTER_DOMAIN>/<USER_NAME>/backend
    chart_path: chart
    summarization:
      enabled: true
      model: llama32
      endpoint: "https://llama-32-kserve-workload-svc.ai501.svc.cluster.local:8000/v1"
      mlflow_prompt: summarization
      mlflow_prompt_version: latest
    information-search:
      enabled: true
      endpoint: "https://llama-32-kserve-workload-svc.ai501.svc.cluster.local:8000/v1"
      model: llama32
      milvus_uri: "http://milvus-test:19530"
      vector_db_id: genaiops_2026_05_25_21_39
      mlflow_prompt: information-search
      mlflow_prompt_version: latest
    feedback:
      enabled: false
    ab_testing:             
      enabled: false         
      mlflow_prompt_b_version: latest 
    guardrails:
      enabled: true
      endpoint: http://canopy-guardrails/v1
      model: llama32
      config: canopy-guardrails
    student-assistant:         # 👈 just add this block ❗︎❗︎❗︎ ❗︎❗︎❗︎ ❗︎❗︎❗︎
      enabled: true
      endpoint: "https://llama-32-kserve-workload-svc.ai501.svc.cluster.local:8000/v1"
      model: llama32
      temperature: 0.1
      vector_db_id: latest
      mcp_url: "http://mcp-gateway-data-science-gateway-class:8080/mcp"   # 👈 the MCP Gateway
      mlflow_prompt: student-assistant
      mlflow_prompt_version: latest
    ```

3. Before we push this change, we need to create `student-assistant` prompt in our prompt registry. Go to OpenShift Dashboard > Gen AI Studio > Prompts under `<USER_NAME>-toolings` project and create `student-assistant` prompt. Then add this below prompt with a nice commit message:

    ```bash
    You are a helpful assistant that helps students with their calendar and studies.
    Today is {datetime.today().strftime('%A %Y-%m-%d')}.

    Your workflow:

    1. If student asks about their schedule ("What lectures do I have?"):
      - Call calendar_get_upcoming_events once, without a category (it returns every kind of event)
      - Show them the results
      - DONE (don't modify anything)

    2. If student asks a question about a topic ("I need help understanding X"):
      - First: call search_knowledge_base with the topic
      - If knowledge base has relevant information: answer their question with that information, DONE
      - If knowledge base has NO relevant information:
        a) Call find_professors_by_expertise to find an expert
        b) Call calendar_get_events_by_date to check for scheduling conflicts
        c) Call calendar_create_event to schedule a meeting with the professor at a free time
        d) Tell the student you scheduled the meeting

    3. If student asks to schedule something outdoors (a study group outside, a field trip, a campus walk):
      a) Call weather_getforecast with latitude "35.7796" and longitude "-78.6382" (our campus)
      b) Pick the day in the forecast with the best weather, and work out its date from today's date
      c) Call calendar_create_event on that day from 15:00:00 to 17:00:00. Always set the name (like "Outdoor study group"),
         the category "Study Group", the level 2, and put the forecast for that day in the content
      d) Tell the student when you scheduled it and why you picked that day
      If the forecast is not available, tell the student and do NOT make up the weather.

    When scheduling with calendar_create_event:
    - Pick a reasonable time that's free (check with get_events_by_date first)
    - Use these parameters: name, category, level, start_time, end_time, content
    - Do NOT include sid, status, or creation_time
    ```


4. Now the calendar system and its MCP server. We want our own instances in test and prod, so we can keep experimenting in our canopy environment while evaluations run in test, and production stays untouched. In canopy you deployed the calendar app with Helm and the MCP server from the catalog; for test and prod we put both into Git as one Argo CD application. Create the folders:

    ```bash
    mkdir -p /opt/app-root/src/genaiops-gitops/canopy/test/calendar-mcp
    touch /opt/app-root/src/genaiops-gitops/canopy/test/calendar-mcp/config.yaml
    mkdir -p /opt/app-root/src/genaiops-gitops/canopy/prod/calendar-mcp
    touch /opt/app-root/src/genaiops-gitops/canopy/prod/calendar-mcp/config.yaml
    ```

    And add the following to both `config.yaml` files:

    ```yaml
    repo_url: https://github.com/rhoai-genaiops/mcp.git
    chart_path: mcp-calendar-app/helm
    fullnameOverride: canopy-mcp-calendar
    calendarMcpServer:
      enabled: true
      name: canopy-calendar-mcp-server
    ```

    With `calendarMcpServer.enabled: true` the chart creates the very same `MCPServer` resource you created from the catalog (same image, same configuration, same name), just from Git instead of a click. That's why it will show up in the OpenShift AI dashboard under `AI hub` > `MCP servers` > **Deployments** for your test and prod projects too.

5. And the MCP Gateway, with the same servers you registered in your canopy environment. Create the folders:

    ```bash
    mkdir -p /opt/app-root/src/genaiops-gitops/canopy/test/mcp-gateway
    touch /opt/app-root/src/genaiops-gitops/canopy/test/mcp-gateway/config.yaml
    mkdir -p /opt/app-root/src/genaiops-gitops/canopy/prod/mcp-gateway
    touch /opt/app-root/src/genaiops-gitops/canopy/prod/mcp-gateway/config.yaml
    ```

    And add this to both `config.yaml` files:

    ```yaml
    chart_path: charts/mcp-gateway
    servers:
      - name: calendar
        prefix: calendar_
        service: canopy-calendar-mcp-server
        port: 8080
        path: /mcp
      - name: weather
        prefix: weather_
        service: mcp-weather
        namespace: ai501
        port: 80
        path: /mcp
    ```

    The backend config above already points the agent at it (`mcp_url`), and the prompt uses the prefixed tool names. We only change the backend in test for now; production gets the agent once it passes the evaluations in the next section.

6. Push the changes to Git..because, you know, GitOps!

  ```bash
    cd /opt/app-root/src/genaiops-gitops/canopy/
    git pull
    git add .
    git commit -m "📆 Agent feature, Calendar MCP and MCP Gateway added 📆"
    git push
  ```

7. Open the Canopy UI, change to the Student Assistant on the left side and ask `I need help understanding quantum chromodynamics.`.  
    The agent should try to find the information, fail, and then find a professor to help you and schedule a call with them.  

    If you don't have the Canopy open any longer, you can find it here: [https://canopy-ui-<USER_NAME>-test.<CLUSTER_DOMAIN>](https://canopy-ui-<USER_NAME>-test.<CLUSTER_DOMAIN>)

    ![ask-canopy.png](images/ask-canopy.png)

    Then plan something outdoors, like `I want to meet my study group outdoors this week. Can you schedule a two hour session on the day with the best weather?`. The agent checks the forecast on the weather server and books the session on your calendar server: two MCP servers, owned by different teams, behind one endpoint, and not a single line of agent code changed 🌦️📆

    Llama 3.2 3B is a small model and these are multi-step tasks, so it may sometimes pick the wrong date, call a tool it doesn't need, or stop before booking (for example with "Let me try searching again."). Try again, or spell out what you want, like `I need help understanding quantum chromodynamics. Can you find me an expert and schedule a meeting with them?`. Open the `Tool Calls & Actions` section to see which tools it really called, and think about what a bigger model would change.
