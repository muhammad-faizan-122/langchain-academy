**LangGraph-C1-M1**

* **Motivation**

  * Standalone LLMs are limited: no tools, no external context, can't handle multi-step workflows.
  * Many LLM applications need **control flow** (steps before/after LLM calls), forming a **chain**.
  * **Chains**: fixed developer-defined flows → reliable.
  * **Agents**: LLM-defined flows → flexible, can choose steps based on problem.

* **Agent Types & Control**
-
  * Low control: simple routers (LLM chooses between a few options).
  * High control: fully autonomous agents (LLM can generate and choose its own steps).
  * Tradeoff: more LLM control → lower application reliability.
  * **LangGraph goal**: maintain reliability even with higher LLM control.

* **LangGraph Concepts**

  * Combine developer intuition with LLM control.
  * Specify fixed steps, interject LLM at arbitrary points → agent behavior.
  * Expressed as **graphs**:

    * Nodes = steps (tool calls, retrieval steps, etc.)
    * Edges = connections between steps.
  * Core pillars: **persistence, streaming, human-in-the-loop, advanced controllability**.

* **LangGraph Studio & Integration**

  * IDE for visualizing, debugging agents.
  * Works well with **LangChain**:

    * Use LangChain for LLM/vector store integrations.
    * Not required but provides convenient interface and interoperability.

* **Course Roadmap**

  * **Module 1**: Foundations

    * Introduce LangGraph studio, core abstractions.
    * Build **router agent** and **generic tool-calling agent**.
  * **Module 2**: Memory

    * Build chatbot with memory → long-running conversations.
    * Demonstrate **persistence**.
  * **Module 3**: Human-in-the-loop & Streaming

    * Add human approvals, editing, and streaming to agents.
  * **Module 4**: Advanced Research Assistant

    * Combine memory, persistence, streaming, human-in-the-loop, parallelization (MapReduce).
    * Build customizable, complex agent.

* **Learning Path Tips**

  * Modules 1–3: foundational, step-by-step agent architectures.
  * Module 4: complex agent, can skip if advanced.
  * Emphasis: understand fundamentals before moving to advanced combinations.



**TheSimplestGraph-M1 — Concise Lecture Notes**

* **Goal**: Build a very simple LangGraph to understand its core parts (state, nodes, edges, and running the graph).

* **Graph Structure**

  * Start → Node 1 (normal edge)
  * Node 1 → Node 2 **or** Node 3 (conditional edge)
  * Node 2 → End
  * Node 3 → End

* **State**

  * A dictionary passed between nodes.
  * Has one key: `graph_state` (stores a string).

* **Nodes (simple Python functions)**

  * All nodes receive the `state` dict.
  * Node 1: append `" I am"` to `graph_state`.
  * Node 2: append `" happy"` to `graph_state`.
  * Node 3: append `" sad"` to `graph_state`.
  * Each node **updates** the value of `graph_state`.

* **Edges**

  * **Normal edge**: direct connection (Start → Node 1).
  * **Conditional edge**: chooses next node based on logic.

    * Function `decide_mood()` randomly picks Node 2 or Node 3 using 50/50 randomness.

* **Building the Graph**

  * Use `StateGraph` to add:

    * Nodes (1, 2, 3)
    * Normal edge (Start → Node 1)
    * Conditional edge (Node 1 → Node 2/3 using `decide_mood`)
    * Final edges (Node 2 → End, Node 3 → End)
  * Compile and visualize (shows dotted line for conditional edge).

* **Running the Graph**

  * Graph follows the **Runnable protocol** → use `invoke()` to run it.
  * Provide initial state, e.g. `{"graph_state": "Hi, this is Lance."}`.
  * Graph execution:

    * Node 1 appends `" I am"`
    * Node 2 or 3 appends `" happy"` or `" sad"`
  * Different results each run due to randomness.

* **Output Example**

  * `"Hi, this is Lance. I am happy"` or
  * `"Hi, this is Lance. I am sad"`

* **Key Takeaway**
  * LangGraph lets you connect simple functions (nodes) with flexible logic (edges).
  * State flows through nodes, and edges decide the path.

**TheSimplestGraph-M1 — Concise Lecture Notes**

* Each module has its own folder, and inside it there is a **studio** directory containing:

  * `requirements.txt` → list of required Python packages
  * Multiple Python scripts → represent different LangGraph graphs
  * `.env` file → stores API keys (must be filled manually)

* You can load the entire **studio directory** as a project inside **LangGraph Studio**.

* Studio setup instructions are provided in:

  * Getting Setup guide
  * Getting Setup video

* Inside LangGraph Studio:

  * You can select and explore graphs (e.g., *Agent*, *Simple Graph*).
  * A visual UI lets you **add initial state** just like in the notebook.
  * A **thread** groups different runs together, helping track the history of graph executions.

    * Think of a thread as a “run history organizer.”

* Running the graph:

  * Add initial state → Submit → Studio shows:

    * Which node runs
    * The flow between nodes
  * You can create a new thread and run again.
  * Conditional edges may route to different nodes (e.g., Node 2 or Node 3 randomly).
  * You can scroll through past runs to compare behavior.

* Studio is useful for:

  * Visualizing graph execution
  * Debugging complex graphs
  * Tracking multiple runs and their differences

* Every module includes a **studio folder**:

  * To run any module’s graphs, simply load its studio directory in LangGraph Studio.
  * Only manual step: set up the `.env` file with your API keys (instructions in README).

* Once `.env` is configured, everything else works automatically.
**TheSimplestGraph-M1**

* Chat models work with **messages** (AI + human messages).

* You can pass a **list of messages** to a chat model → it returns an **AI message** with content and metadata.

* Tools can be attached to chat models.

  * Example: a simple function `multiply(a, b)` can be bound as a tool.
  * When the LLM sees a question like *“What is 2 multiplied by 3?”*, it outputs a **tool call**, not plain text.

* To use these ideas inside **LangGraph**, messages must be part of the **graph state**.

* Graph state example:

  * `messages: List[Message]`
  * Normally, LangGraph replaces state values, but for conversations we need to **append** new messages.

* Solution: use a **reducer function** → it adds new messages to the existing list instead of replacing them.

* LangGraph has a built-in **add_messages** reducer, so messages automatically append to history.

* Building the graph:

  * Define message state with reducer.
  * Add a single node that invokes the chat model with tools.
  * Connect edges: `start → chat_model_node → end`.

* When the graph runs:

  * If input is normal text → LLM returns normal AI message.
  * If input triggers a tool call → LLM returns a **tool call** with arguments and tool name.

* Final result: A chain in LangGraph that combines

  * message history,
  * chat model responses,
  * and tool calling
    all inside a simple graph flow.
**TheSimplestGraph-M1**

* A router decides whether the LLM should answer directly or call a tool, based on the user's input.
* If input is relevant to a tool, the model returns a *tool call*; otherwise, it returns a normal text response.
* This routing behavior makes the LLM act like a simple agent directing the flow of the application.
* The updated graph includes two ideas:

  * A **tool node** that can actually run the tool function (e.g., multiply).
  * A **conditional edge** that checks the LLM output and routes to the tool node only if a tool call is detected.
* LangGraph provides built-in components:

  * **ToolNode** – runs the actual tool function.
  * **ToolsCondition** – automatically checks if the model output is a tool call.
* Workflow example with input *“multiply 3 and 4”*:

  * LLM outputs a tool call → conditional edge routes to tool node → tool runs and returns result.
* Workflow example with input *“hello world”*:

  * LLM outputs plain text → conditional edge sends directly to end → no tool execution.
* Studio allows visualizing router behavior:

  * You can clearly see paths for direct LLM responses vs tool-call paths.
  * Tool calls display tool name and formatted arguments.
* Router behavior summary:

  * Direct text → goes to end.
  * Tool call → goes to tool node → tool result returned to user.
**Agent-Final-Update-Intro-M1**

* Built a simple router for chat model: decides between making a tool call or responding in natural language.
* Conditional edges route either to a tool node or directly end the conversation.
* Key modification: send tool output back to the model to form a loop → basis of **ReAct architecture**.

**ReAct Architecture Components:**

* **Act:** Model calls tools.
* **Observe:** Tool output is passed back to the model.
* **Reason:** Model reasons about tool output and decides next action.
* Loop continues until problem solved or a max recursion limit is reached.

**Implementation Steps:**

* Set up tools and bind to the model.
* Define system message (e.g., "helpful assistant tasked with arithmetic").
* Add edge from tools node back to assistant node → enables continuous tool calls.
* Example: sequential tool calls:

  1. Add 3 + 4 → 7
  2. Multiply 7 × 2 → 14
  3. Divide 14 ÷ 5 → 2.8 final answer

**Using LangSmith for Tracing:**

* Provides tracing and evaluation of agent runs.
* Log project using environment variables (LangChain API key & project name).
* Access traces in LangSmith:

  * See assistant invocations, system prompts, human input.
  * Monitor tool calls and their outputs.
  * Inspect payloads, token usage, and latency.
* Useful for debugging, understanding model flow, and complementing Graph Studio.
**Agent_Memory-Final-Re-shoot-Intro-M1**

* **ReAct architecture recap:**

  * **Act:** Call tools.
  * **Observe:** Feed past tool outputs to the LLM.
  * **Reason:** Decide next action or end.

* **Problem:** Without memory, consecutive graph executions cannot retain state.

  * Example: “multiply that by two” fails if previous result isn’t remembered.

* **Solution – Memory via Checkpoints:**

  * **Checkpoints:** Save graph state at each step.

    * Store state, next node, metadata, checkpoint ID.
  * **Threads:** Collection of checkpoints for a session.
  * **Memory Saver:** Simple in-memory key-value store.
  * Compile graph with checkpoint to enable persistence.

* **How it works:**

  1. Run first operation: add 3 + 4 → 7.
  2. Save state in thread ID.
  3. Second operation: multiply “that” by 2 → retrieves 7 from thread → 14.
  4. Agent continues using prior state seamlessly.

* **Graph Studio Integration:**

  * Studio auto-handles persistence using LangGraph API (Postgres backend).
  * Natural language input is converted to structured tool calls.
  * Tool nodes execute functions (e.g., multiply) → result returned to assistant → final natural language response.
  * Example: Multiply 2 × 3 → tool call → result 6 → returned as natural language answer.

**Deployment-M1**

* We’ve built an agent with memory that can:

  * Call tools
  * Check results and reason
  * Make further tool calls or end
  * Persist state in-memory

* **Deployment question:** How to move from notebook to production?

* **LangGraph concepts:**

  * Python library for creating agents
  * Provides API with task queue and persistence
  * API can be hosted on LangGraph Cloud (connect GitHub repo)

    * Offers monitoring, tracing, documentation
  * Studio uses this API as backend (can run locally or cloud)
  * LangGraph SDK: Python library for interacting programmatically with graphs

* **Local testing:**

  * Studio packages code with API
  * SDK can connect via local URL
  * List and run graphs/agents locally
  * Manage state with threads

* **Cloud deployment (LangSmith):**

  * Create new deployment → connect GitHub repo → get deployment URL
  * Provides monitoring, traces, and interaction
  * SDK can switch from local URL to cloud URL using `LANGSMITH_API_KEY`
  * Same workflow as local: list graphs, create threads, run agents

* **Takeaway:**

  * Deployment workflow: GitHub repo → LangSmith deployment → Cloud URL → SDK interaction
  * Seamless transition from local testing to cloud-hosted agents

**State-Schema-Final-M2**

* Module 1 recap: built an agent with memory, capable of using tools, reasoning, observing outputs, persisting state, and supporting long conversations via LangGraph.
* Module 2 focus: deeper dive into **state and memory**.
* **State schema**: defines structure and data types for a LangGraph state graph.

  * Commonly used: **type dict** (dictionary with type hints).
  * Example: `state = {"name": str, "mood": Literal["happy","sad"]}`.
* **Graph usage**:

  * Nodes can be connected conditionally based on state.
  * Example: `decide_mood` node directs flow to node 2 or 3 depending on `mood`.
  * Invoking graph: pass a dict state → works as expected.
* Alternative schema: **Python data classes**

  * Syntax is concise, access via dot notation (e.g., `state.name`).
  * Minor differences compared to dicts.
* **Limitation**: type hints in dicts and data classes **not enforced at runtime**.

  * Example: assigning invalid mood (`"mad"`) does **not raise error**.
* **Solution**: **Pydantic** for runtime validation

  * Define state with Pydantic models, specify types and validators.
  * Example: mood validator allows only `"happy"` or `"sad"`.
  * Passing invalid value raises error immediately.
* Conclusion: Pydantic ensures **state values are validated** before use in LangGraph.


# State-Reducers-Final-Intro-Re-Film-M2

* **LangGraph state schema**: Can use TypedDicts, Pydantic objects, or Dataclasses. Defines structure of state.

* **Reducers**: Define how state updates happen on specific keys/channels. Prevent conflicts when multiple nodes update the same key simultaneously.

* **Single node example**:

  * Incrementing a key (`foo`) simply overwrites previous value by default.
  * LangGraph doesn’t know preferred update method unless specified.

* **Branching nodes example**:

  * Nodes running in parallel updating the same key can cause `InvalidUpdateError`.
  * One update per key per step is allowed by default.

* **Using reducers**:

  * Apply `Annotated` type with reducer function to a key.
  * Example: `operator.add` for lists → appends values instead of overwriting.
  * Handles simultaneous updates in multiple nodes safely.

* **Custom reducers**:

  * Useful for edge cases like `None` values.
  * Define a function to safely combine or process updates.

* **Messages management**:

  * `MessagesState` has built-in `messages` key and `add_messages` reducer.
  * Can define custom `TypedDict` equivalent to built-in `MessagesState`.
  * `add_messages` appends new messages or overwrites by message ID.
  * `RemoveMessage` allows deleting messages by ID, useful for culling history.

* **Key takeaways**:

  * Reducers prevent conflicts in parallel updates.
  * Built-in or custom reducers handle special cases like null values or message updates.
  * Managing message history efficiently is possible using `add_messages` and `RemoveMessage`.



# Multiple-Schemas-Re-Film-Final-M2

* Graph nodes usually communicate through a single schema containing input and output keys.
* Sometimes, internal nodes exchange information not needed by the user—this can stay private.
* **PrivateState**: used for intermediate computations between nodes; not exposed in final graph output.
* **OverallState**: represents the public state returned to the user; contains relevant keys.
* Nodes can read from one state and write to another (e.g., read `OverallState`, write `PrivateState`).
* Example: `node1` writes to `PrivateState`, `node2` reads `PrivateState` and writes to `OverallState`.
* Final user output includes only `OverallState` keys; `PrivateState` remains internal.
* Can define **custom input/output schemas** different from OverallState to filter what user provides and receives.

  * Example: Input schema includes only `question`.
  * Output schema includes only `answer`.
* Type hints help specify which part of the state nodes read/write.
* This mechanism allows fine control over visibility of intermediate values in graph computations.
# Filtering-and-Trimming-Final-Update-Intro-M2

* Reviewed concepts: customizing graph state, custom state reducers, multiple graph state schemas.
* Goal: Build a chatbot with long-term memory using LangGraph.

**Working with Messages in Chatbots**

* Chatbots use messages; handling long conversations can be token-intensive and costly.
* Pass a list of messages to a chat model using `MessagesState`.
* Single node graph can invoke LLM based on messages in state.

**Managing Long Conversations**

* Long dialogues = high token usage → higher latency and cost.
* Solution: **Filter messages** by keeping only the last N messages.

  * Define `filter_messages(state)` → remove older messages using `RemoveMessage`.
  * `add_messages` reducer automatically updates state after removal.
* Example: Preserve only the two most recent messages, clip preamble, invoke LLM → get final answer.

**Subset Invocation Without Modifying State**

* Can invoke chat model with only part of message list (e.g., last message) without changing graph state.
* Append new questions and previous LLM output to message list, but LLM sees only the intended message.

**Validation with LangSmith**

* Check graph invocations to confirm LLM receives only filtered messages.
* Filtering ensures full message history is preserved in state while restricting LLM input.

**Trimming Messages**

* Trim messages based on token count to fit LLM context window.

* Use `trim_messages` from `langchain_core`:

  * `num_tokens`: limit total tokens.
  * `strategy="last"`: start from most recent messages.
  * `allow_partial=True/False`: cut messages partially or keep complete messages.

* Trimming helps reduce token usage for long-running conversations while maintaining context.

* **Key takeaway:** Filtering and trimming allow efficient, cost-effective management of messages in chatbots with long-term memory.


# Chatbot-memory-Update-Intro-M2

* Built on previous modules: customized graph, state schema, reducer, trimming/filtering messages.
* Goal: Use LLMs to maintain a **running summary** of conversations for better compression than just filtering messages.

**Setting up the conversation summary:**

* Add `summary` key to `MessagesState` (alongside existing `messages` key).
* `call_model` node:

  * If summary exists, include it in messages.
  * Otherwise, pass messages to LLM and return response.
* `summarize_conversation` node:

  * Extends existing summary with new info.
  * Otherwise, generates a new summary from conversation.
* Conditional message trimming:

  * Keep only 2 most recent messages; old messages removed.
  * Trigger summarization if messages exceed a threshold (e.g., 6 messages).

**Persistence & long-running conversations:**

* Use **MemorySaver checkpointer** (in-memory key-value store) to persist state across graph executions.
* Each step saves a **checkpoint** with the current state, linked by a **thread ID**.
* Chatbot can resume conversation using saved thread.

**Example flow:**

* User introduces self → LLM responds.
* Ask questions like "What's my name?" → LLM uses full saved state to answer.
* Conversation grows beyond threshold → summary is created, compressing old messages.
* Summary allows **long-running conversation** without exceeding token limits.

**Key benefits:**

* Reduces message length while retaining important context.
* State persistence allows multi-turn conversations over time.
* Efficient token usage due to continuous summarization.

**Testing in LangSmith:**

* Each invocation is independent but uses external memory to access full conversation.
* Summary triggers automatically after threshold messages, maintaining updated internal summarization.
* Supports indefinite, token-efficient conversation with LLM assistant.


**Chatbot-external-memory-M2**

* Chatbot can support long-running conversations using **two memory methods**:

  1. **In-memory checkpointer** – persists conversation only for the current notebook session.
  2. **Summarization** – reduces token usage by summarizing older messages after a certain count (e.g., 6 messages).

* **Limitation of in-memory:** lost on notebook restart; does not persist across sessions.

* **External database checkpointers** (for persistent memory):

  * Examples: **SQLite** (lightweight, fast, good for testing), **Postgres** (suitable for production).
  * SQLite stores chat state on local disk; survives notebook restarts.

* **Implementation steps** with SQLite:

  * Import SQLite and define memory checkpointer.
  * Connect chatbot to the checkpointer.
  * On new messages, chatbot generates summaries and saves to state.
  * Retrieve state using thread ID to continue conversation across sessions.

* **Benefits of SQLite checkpointer:**

  * Persists state locally.
  * Allows continuing conversations even after notebook kernel restart.

* **LangGraph Studio integration:**

  * Studio provides **built-in persistence layer** (Postgres) automatically.
  * Same chatbot code works in Studio with persistence across sessions.
  * Can manage multiple conversation threads with thread IDs.

* **Real-time conversation behavior:**

  * Chatbot responds to user input.
  * Summarizes after a set number of messages.
  * Older messages are condensed to maintain long conversation history efficiently.

* **Summary of persistence flow:**

  * **Notebook mode:** SQLite → persists locally.
  * **Studio mode:** Postgres → built-in, automatic persistence.
  * Enables resuming conversations seamlessly, managing multiple threads, and keeping long-term chat history.
**Streaming-Interruption-Final-M3**

* Module builds on previous work with stateful chatbots and memory. Focus: *human-in-the-loop* interactions and streaming in LangGraph.
* **Streaming in LangGraph**: Two main methods:

  * `.stream` → synchronous
  * `.astream` → asynchronous
* **Two types of state streaming**:

  * **Values** → full state after each node runs (shows both user input & AI response).
  * **Updates** → only the changes made by the node (shows new AI message or new data added).
* **Example**: Node sequence A → B → C

  * *Values*: prints cumulative state after each node.
  * *Updates*: prints only node-specific updates.
* **Streaming LLM tokens**:

  * `.astream_events` streams events from LLM nodes.
  * Event keys: `event` (type), `name`, `data`, `metadata` (includes `langgraph_node`).
  * Can isolate events from specific nodes, e.g., conversation node with OpenAI LLM.
  * `data.chunk` provides partial AI message content for real-time streaming display.
* **Streaming via LangGraph API**:

  * Use SDK to connect to running graphs, create threads, supply inputs, specify `stream_mode`.
  * Events include type, data (state payload), metadata.
  * Special *messages mode*: only for API, streams chat messages.

    * Attributes: `metadata`, `messages/complete` (full messages), `messages/partial` (LLM token stream).
* **Practical uses**:

  * Real-time monitoring of chatbot outputs.
  * Streaming tool calls and AI responses for live feedback.
  * Easily process and format partial messages for user display.

This lecture focuses on understanding **streaming options, types of streamed data, and using LangGraph SDK/API for real-time chatbot interaction**.
**Breakpoints-First-Half-M3**

* **Streaming & Human-in-the-Loop**

  * Streaming emits graph state at every step, enabling human oversight.
  * Main uses of human-in-the-loop:

    * **Approval**: Approve agent actions (e.g., tool use, database writes).
    * **Debugging**: Rewind graph to reproduce or prevent issues.
    * **Direct editing**: Modify graph/agent state via human input.

* **Breakpoints Concept**

  * Breakpoints pause graph execution at a specific node.
  * Types: `interrupt_before` (pause before node), `interrupt_after` (pause after node).
  * Example: Pause before a tools node to approve agent tool use.

* **Graph Execution & State**

  * Graph = control flow of nodes and edges.
  * Each step has a **state checkpoint** containing metadata (next node, checkpoint ID).
  * **Thread** = collection of checkpoints; **StateSnapshot** = current state of a node.
  * Methods:

    * `graph.get_state()` → current checkpoint.
    * `graph.get_state_history()` → full checkpoint history.
    * `graph.stream(None, thread_id)` → resume execution from current checkpoint.

* **Approval Flow Example**

  * Start new thread → pass initial input → AI responds → pause at tools node.
  * Human approval input: if “yes”, continue graph execution.
  * Resumes from current state seamlessly; next nodes execute automatically.

* **LangGraph API Breakpoints**

  * `interrupt_before` can be passed via API, no need to predefine in code.
  * Workflow:

    * Get agent URL from Studio → create new thread → pass HumanMessage.
    * Pause at specified node → human approves → graph continues.
  * Can also define breakpoints directly in code (`compile` method) for Studio execution.

* **Key Takeaways**

  * Breakpoints allow precise control over graph execution.
  * Enable human approvals, debugging, and state inspection.
  * Flexible: can be applied via API or code, integrated with Studio.
**Editing-State-M3**

* Human-in-the-loop can be used for approval, debugging, and editing graph state.
* Breakpoints allow stopping the graph for inspection and potential state modification.
* `interrupt_before` can pause execution before a node (e.g., assistant) to inspect or modify state.
* Use `graph.get_state(thread)` to retrieve the current state snapshot of a thread.
* `graph.update_state` allows modifying the graph state by passing a new human message; messages are appended unless the ID matches.
* After state update, resuming the thread lets the LLM see updated messages and continue execution.
* Steps to edit state:

  * Pause at a breakpoint.
  * Inspect state.
  * Update state with new message.
  * Resume thread to continue execution.
* In LangGraph Studio:

  * Breakpoints can be manually added before any node.
  * State edits can be applied via Studio UI; fork thread if state changes.
* LangGraph API allows programmatic state editing similar to Studio using the SDK.

  * Retrieve current state.
  * Modify message content.
  * Apply `update_state`; using the same message ID overwrites existing message.
  * Resume thread to process updated state.
* Dummy human feedback nodes can be added to inject user input systematically at specific points.

  * Acts as a no-op node that accepts feedback.
  * Use `update_state` with `as_node human_feedback` to apply user modifications.
  * Thread continues as if the node executed naturally.
* Overall workflow: break → inspect → update → resume → optionally inject feedback → finalize AI output.
# Dynamic-Breakpoints-M3

* **Breakpoints**: Points in a graph where execution stops for debugging, human approval, or state editing.

* **Dynamic Breakpoints**: Internal breakpoints triggered by conditions in the graph state (e.g., input length).

* **NodeInterrupt**: Mechanism to pause graph execution dynamically based on conditions.

* **Example**:

  * Graph with 3 steps.
  * Step 2 has NodeInterrupt if input length > 5.
  * Input `"Hello world"` triggers interrupt, stopping execution at step 2.

* **State Inspection**:

  * `state.task` shows current task schedule and NodeInterrupt messages.
  * Graph cannot continue unless state changes.

* **Updating State**:

  * Use `graph.update_state(thread_config, new_value)` to modify input/state.
  * Example: change input from `"Hello world"` → `"hi"` to bypass interrupt.
  * Graph continues execution to next steps after state update.

* **Using LangGraph API for Dynamic Breakpoints**:

  * Connect via SDK, create a new thread with input.
  * Stream outputs and check state using `threads.get_state`.
  * NodeInterrupt pauses execution at the conditional step.
  * Update state via `thread_id` to resume and complete graph execution.

* **Key takeaway**: Dynamic breakpoints allow conditional pausing and state-driven control of graph execution.
# Time-Travel-M3

* **Human-in-the-loop motivations:**

  * Approval: manually approve certain nodes in the graph.
  * Editing: manually edit the graph state.
  * Debugging: viewing, replaying, and forking prior states (called **time travel**).

* **Graph states and checkpoints:**

  * `graph.get_state(thread_id)`: gets current state as a **StateSnapshot** (checkpoint).
  * `graph.get_state_history(thread_id)`: returns a list of all checkpoints in sequence.
  * **StateSnapshot:** contains messages, metadata (e.g., next node, checkpoint_id).
  * Checkpoints capture state and relevant metadata at each step.

* **Replay vs Re-execute:**

  * `graph.stream(thread_id)`: continues from current state.
  * `graph.stream(thread_id, checkpoint_id)`: **replays** from a previous checkpoint without re-executing.
  * Re-execution happens only when using a new, forked checkpoint not seen before.

* **Forking states:**

  * `graph.update_state(thread_id, state)`: creates a new checkpoint from current state.
  * Fork from prior checkpoint: pass `checkpoint_id` to create new branch.
  * Can overwrite messages by supplying message `ID`; otherwise, messages append.
  * Forked checkpoint can be rerun; new nodes after fork are executed normally.

* **Visualization and understanding flow:**

  * Graph = nodes + edges (control flow).
  * Steps = sequential node execution; parallel nodes treated as separate steps.
  * Checkpoints wrap state at each step.

* **Using LangGraph API for time travel:**

  * Initial run: normal agent execution.
  * Replay from checkpoint: supply `checkpoint_id` → replays previous execution.
  * Fork from checkpoint: modify state and `update_state` → creates new checkpoint → re-execute nodes after fork.

* **Forking in Studio (UI):**

  * Easier to explore alternative trajectories compared to SDK.
  * Can edit message payloads directly, rerun forked states, and inspect results.
  * Useful for complex graphs with multiple decision points.

* **Example use cases:**

  * Modify human input from “2 × 3” → “5 × 3” or “3 × 3” and see updated tool results.
  * Explore alternative results from different tool outputs.

* **Key takeaway:**

  * Time travel in LangGraph enables **debugging, exploring, and experimenting** with different graph states efficiently using replay and fork mechanisms.

**Parallelization-M4**

* Module 4 introduces controllability and multi-agent workflows, building on human-in-the-loop concepts from Module 3.
* **Parallelization (Fan In / Fan Out)**:

  * Linear graph (A → B → C → D) overwrites state at each node.
  * Parallel nodes (B and C from A) cause conflict if writing to the same state key simultaneously.
  * **Solution**: Use a **reducer** to aggregate updates (e.g., append updates to a list).
* **Reducers**:

  * Handle simultaneous state updates in parallel nodes.
  * Can be customized to control ordering (e.g., sort updates).
* **Parallel branches**:

  * Different branches can run concurrently, but downstream nodes wait for all parallel branches to finish.
  * Default update order is determined by the graph; custom reducers can modify it.
* **Practical Example**:

  * Define state with keys: `question`, `answer`, `context` (list with reducer).
  * Two search nodes (Web and Wikipedia) run in parallel, writing to the same `context` key.
  * Answer node collects `question` and aggregated (collected together or combined into one) `context` to generate response via LLM.
* **Key Takeaways**:

  * Always handle state conflicts with reducers in parallel nodes.
  * Reducers allow aggregation and ordering of updates.
  * Parallelization enables simultaneous information retrieval from multiple sources for later use.
* **LangGraph Studio / SDK**:

  * Visualize and interact with graphs.
  * Retrieve final answers while intermediate updates can be inspected optionally.

**Sub-Graphs-M4**

* **Purpose of Sub-Graphs:**

  * Allow creation and management of separate states within parts of a graph.
  * Useful for multi-agent systems where agents have their own states.

* **Communication Between Parent and Sub-Graphs:**

  * Shared data is managed via **overlapping keys**.

    * Example: `docs` key shared from parent to sub-graphs.
    * Sub-graph outputs like `summary_report` or `failure_report` shared back to parent.
  * Sub-graphs can have internal keys (e.g., `summary`, `failures`) not exposed to parent.

* **Example Setup:**

  * Define log structure using `TypedDict`.
  * Create two sub-graphs:

    1. **Failure Analysis Sub-Graph**

       * Extracts failures from logs.
       * Generates a summary.
       * Uses output state schema to return only relevant info.
    2. **Summarization Sub-Graph**

       * Generates summary of logs.
       * Optional functions like sending summary to Slack.
       * Maintains its own output state schema.

* **Parent Graph Integration:**

  * Parent graph state includes `cleaned_logs` to pass to sub-graphs.
  * Sub-graphs return processed data to parent (e.g., `processed_logs`).
  * Reducers handle keys written by multiple sub-graphs to prevent collisions.
  * `cleaned_logs` does not need a reducer if not part of sub-graph output schema.

* **Execution Flow:**

  * Parent graph runs `clean_logs` node.
  * Both sub-graphs run in parallel.
  * Results combined and returned to parent.

* **Benefits of Sub-Graphs:**

  * Makes traces more readable in large graphs.
  * Sub-graphs are **collapsible**, easy to inspect internally without cluttering overall trace.
  * Helps manage complexity in multi-component systems.
**Map-Reduce-M4 Lecture Notes**

* **Topic:** MapReduce in LangGraph for multi-agent research assistant.

* **Purpose:** Efficient task decomposition and parallel processing using two phases:

  * **Map phase:** Break a task into subtasks and run in parallel.
  * **Reduce phase:** Aggregate results from parallel tasks.

* **Toy Example:**

  * Map: Generate a list of jokes for given subjects.
  * Reduce: Select the best joke from the list.

* **State Management:**

  * `topic`: user-provided topic.
  * `subjects`: list of subjects generated for the topic.
  * `jokes`: list of jokes produced for each subject (aggregated using a reducer).
  * `BestJoke`: stores index of the selected best joke.

* **Key Steps:**

  1. **Generate topics:**

     * Use `with_structured_output` to constrain output to a list of strings.
  2. **Map step (Generate jokes):**

     * `Send API` iterates over `subjects`, spawning a `generate_joke` node for each subject.
     * Each node writes joke to the `jokes` list using a reducer.
     * Supports flexible, arbitrary state per node.
  3. **Reduce step (Select best joke):**

     * Aggregate `jokes` list.
     * Pass to `best_joke_prompt`.
     * Return index of best joke according to LM output.

* **Automation Features:**

  * `Send API` automatically spawns nodes based on list length.
  * Nodes can have independent state from overall graph state.
  * Parallelization handled without manually drawing edges.

* **Visual Workflow (LangSmith):**

  * Shows step-by-step execution: generate topics → spawn joke nodes → aggregate → select best joke.
  * Demonstrates efficiency and automation of MapReduce with structured outputs.

This captures MapReduce implementation in LangGraph with structured outputs, parallel execution, and automated aggregation.


# Research-Assistant-M4

* **Goal:** Build a multi-agent AI system to automate open-ended research efficiently.

* **Challenges with raw LLMs:** Poorly suited for real-world workflows and structured outputs.

* **Key Features of the System:**

  * **Source selection:** Access to arbitrary sources (web search, Wikipedia, custom indexes).
  * **Planning process:** Break user topic into subtopics; assign AI analysts to each.
  * **Human-in-the-loop:** Refines subtopics and analyst focus before full research begins.
  * **Dialogue orchestration:** Analysts ask questions to an expert with access to sources; multi-turn conversations captured.
  * **Parallelization:** MapReduce used to run research and interviews simultaneously.
  * **Synthesis:** Gather all results and generate a final structured report.

* **Analyst Generation:**

  * Analysts defined with role, affiliation, focus area.
  * Human feedback can modify or add perspectives before heavy research starts.
  * LLM produces a list of analysts adhering to a structured schema.

* **Interview Process:**

  * Analysts generate questions using prompts based on their persona and goals.
  * Questions converted into concise search queries.
  * Sources queried (e.g., Tavily, Wikipedia) and results aggregated in a context key.
  * Expert generates answers using context; preserves sources and follows instructions.
  * End conditions: maximum turns reached or analyst signals completion (“thank you very much”).
  * Each interview saved and summarized into a report section.

* **Parallelization & Final Report:**

  * Multiple interviews run in parallel using MapReduce.
  * Sections aggregated into final report with introduction, body, conclusion, and sources.
  * System customizable: number of analysts, sources, max turns, and content per source.

* **Tools & Implementation:**

  * **LangSmith:** Used for tracing, visualizing message history, and debugging.
  * **Studio/Notebook:** Supports running full flow, adding human feedback, and monitoring phases.

* **Key Concepts Illustrated:**

  * Memory, human loop, controllability in a multi-agent research system.
  * Structured LLM outputs combined with human feedback improve research quality.
  * Parallelized interviews and MapReduce reduce latency and enhance efficiency.

* **Outcome:**

  * Fully automated, adaptable research assistant capable of producing high-quality, structured reports.
  * Demonstrates integration of multi-agent systems, human feedback, and structured AI workflows.
# Conceptual-(3)-M5

* Module 5 of LangChain Academy focuses on **long-term memory** in AI applications.
* **Example app:** Task Maestro — manages ToDo lists, user profile, and preferences using natural language.
* **Key features demonstrated:**

  * Update user profile and task instructions naturally.
  * Tasks are stored locally, accessible across sessions.
  * AI can prioritize tasks based on deadlines and user preferences.
* **Memory types in AI:**

  * **Short-term memory:** conversation history within a single session/thread.
  * **Long-term memory:** information persists across sessions (e.g., ToDos, user profile, preferences).
* **Memory mechanisms:**

  * Short-term: checkpointing, summarization, filtering.
  * Long-term: LangGraph Store.
* **Memory use in AI:** pass memory to LLMs for personalized responses.
* **Types of human memory mapped to AI agents:**

  * **Semantic:** facts (user profile, ToDos).

    * Can be stored as a **single profile** or **collection/list**.
    * Trade-off: single profile easy to retrieve, hard to scale; collections scalable, retrieval can become complex.
  * **Episodic:** experiences/past agent actions (few-shot examples, prior tool usage).
  * **Procedural:** instructions (agent prompts, LLM can improve instructions via feedback).
* **Memory updating strategies:**

  * **Hot-path:** update memory during user interaction (real-time, may affect performance).
  * **Background:** update memory asynchronously (safer for performance, needs frequency tuning).
* **Course goal:** build a **memory agent** capable of:

  * Writing and updating **long-term memories** (ToDos, profile).
  * Updating its own **procedural instructions**.
  * Using semantic and procedural memory effectively in AI agents.

