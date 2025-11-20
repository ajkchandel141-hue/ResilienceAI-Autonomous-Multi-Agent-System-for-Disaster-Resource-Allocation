# ResilienceAI-Autonomous-Multi-Agent-System-for-Disaster-Resource-Allocation
A Collaborative LLM-Powered Framework for Real-Time Prioritization and Dispatch in Dynamic Emergency Environments.
1. Introduction and Motivation
The effectiveness of any disaster response operation hinges on the speed and accuracy of resource allocation. In the critical "golden hour" immediately following a major catastrophic event—such as a large earthquake, widespread flooding, or a mass casualty incident—conventional human-led command and control systems frequently fail due to information overload, communication breakdown, and the sheer volume of dynamic variables. Decisions regarding which sites receive medical aid, heavy rescue equipment, or food supplies are often bottlenecked, leading to delayed response times and preventable loss of life.
The ResilienceAI project addresses this critical challenge by proposing an Autonomous Multi-Agent System (MAS) powered by Large Language Models (LLMs). Our system is designed not merely to assist, but to operate as a cohesive, collaborative crew capable of real-time perception, sophisticated planning, and autonomous execution. By delegating distinct responsibilities to specialized agents, we aim to build a robust framework that can ingest vast amounts of chaotic, unstructured data, rapidly convert it into actionable insights, and orchestrate resource deployment with an efficiency unachievable by human teams under extreme duress. The capstone focuses on designing, implementing, and rigorously evaluating this MAS workflow, ensuring high throughput and resilience in a dynamic simulated emergency environment.
2. Detailed System Architecture: The Three-Agent Crew
The ResilienceAI system is composed of three interconnected, specialized agents that form a closed-loop execution cycle.
2.1 Agent 1: The Scout Agent (Information Gatherer)
Primary Role: Perception and Data Structuring. The Scout Agent acts as the system's eyes and ears, managing the initial chaos of incoming data and translating it into a uniform, machine-readable format.
Core Functionality (Tools):
API Ingestion Tool (Mocked): Connects to simulated streams of information, including:
Drone Feeds: Text transcripts or metadata summarizing observed damage (e.g., "Building collapse, 3rd street and Elm, evidence of multiple persons trapped").
911 Transcripts/Social Media: Unstructured, emotionally charged text reports.
Sensor Data: Simple feeds reporting infrastructure status (e.g., "Gas line breach, sector 4").
Natural Language Processing (NLP) Tools: The LLM's primary function here is to use its reasoning and NLP capabilities to perform Named Entity Recognition (NER), sentiment analysis, and summarization. It must reliably extract key entities: Location (GPS/Address), Incident Type, Estimated Severity, and Number of Victims.
RAG Component Integration: The Scout Agent has access to a dedicated vector store containing standard operating procedures, historical disaster response data, and geographic information (e.g., hospital locations, pre-approved staging areas). If a transcript uses ambiguous terminology, the RAG component provides context for accurate interpretation.
Communication/Output: The Scout Agent's final output is a standardized JSON data structure for each new incident, ensuring the downstream agents receive clean, structured input.
2.2 Agent 2: The Prioritization Agent (Decision Maker & Planner)
Primary Role: Task Decomposition, Urgency Scoring, and Scheduling. This is the central intelligence of the system, responsible for strategic planning and resource deployment logic.
Core Functionality (Tools):
Urgency Scoring Algorithm (LLM Reasoning): The Prioritization Agent applies a weighted scoring algorithm to the structured data received from the Scout Agent. The urgency score (U) is calculated based on several critical factors:
U = W_H(\text{Health Risk}) + W_A(\text{Accessibility}) + W_T(\text{Time Sensitivity}) - W_R(\text{Resource Requirements})
W: Defined weights (configurable by human operators).
Health Risk is derived from the estimated number of victims and type of injury (e.g., structural collapse vs. minor flooding).
Accessibility factors in real-time road blockage data (from the Scout Agent or a simulated map API).
Resource Requirements helps prevent assigning high priority to tasks that cannot currently be completed due to lack of specialized equipment.
Task Management & Scheduling: The agent maintains a live queue of tasks, constantly re-ranking them as new data arrives or as the Dispatch Agent reports updates. It also translates a prioritized incident into a granular Task object (e.g., "Rescue team 3, retrieve 5 victims from collapsed building, priority 1").
Communication/Output: The Prioritization Agent sends the top-ranked Task (a JSON object including target location, required resources, and urgency score) to the Resource Dispatch Agent. It simultaneously updates the central state displayed in the User Interface.
2.3 Agent 3: The Resource Dispatch Agent (Logistics & Execution)
Primary Role: Inventory Management, Route Planning, and Execution Simulation. This agent is the executor, translating abstract tasks into physical actions.
Core Functionality (Tools):
Live Inventory Tool (Mocked Database): Maintains the real-time status and location of all operational resources (e.g., 5 Ambulance Teams at Staging Area X, 2 Search & Rescue Teams currently en route to Site Y, 1 is idle).
Route Optimization Tool (Mocked API): Given a resource's current location and a task's target location, this tool calculates the optimal route and estimated time of arrival (ETA), accounting for known blockages or hazards. This tool is critical for minimizing travel time.
Execution Simulator: Since the project operates in a simulated environment, this tool marks the assigned resource as "en route" and, after a calculated ETA delay, marks the task as "completed" or "failed" based on a predefined or LLM-determined probability (e.g., high damage site has a higher failure rate).
Communication/Output: Upon successful assignment, it sends a "Resource Allocated" confirmation to the Prioritization Agent. Crucially, upon simulated completion, it sends a "Task Status Update" back to the Prioritization Agent, triggering the feedback loop.

Key Technical Requirements and Deliverables
3.1 Framework Selection and Tool Definition
The system will be implemented using Python, leveraging an agent orchestration framework (such as CrewAI or LangGraph) to define the agents, their roles, and their sequential or conditional execution flow. All external dependencies (e.g., Google Maps API for routing, resource database) will be implemented as self-contained Python functions, known as "tools," which the LLMs are explicitly instructed to use.
3.2 RAG Implementation
The RAG component for the Scout Agent will use an embedded database (e.g., ChromaDB) to store unstructured text documents (e.g., "Protocol for Chemical Spill," "Standard First Aid Guide"). When the Scout Agent encounters a potentially hazardous or specialized scenario, it will query the vector database for relevant documentation before structuring the final incident report, improving the quality of the structured data sent downstream.
3.3 Communication Protocol (JSON Schema)
The stability of the system relies on structured communication. All inter-agent messages will conform to a strict JSON schema. For example, the Scout Agent's output will follow this structure:{
"incident_id": "INC-2025-001",
"location": {"latitude": 34.0522, "longitude": -118.2437},
"incident_type": "Structural Collapse",
"victim_count_estimate": 10,
"hazard_level": "High",
"required_resource_type": ["Heavy Rescue", "Medical Team"]
}
Multi-Agent Coordination and Feedback Loop
The feedback loop is the most innovative and critical component of ResilienceAI.
Initial Flow: Scout structures data \rightarrow Prioritization scores and ranks \rightarrow Dispatch assigns resource.
Execution & Monitoring: The Dispatch Agent simulates the resource deployment time.
Adaptive Feedback:
Success: If the resource successfully completes the task, the Dispatch Agent informs the Prioritization Agent to remove the task from the queue and update its internal state (e.g., the team is now available at a new location).
Failure/Change: If the Dispatch Agent reports a failure (e.g., the route is blocked, or the assigned team reported the victim count was 5x the initial estimate), the Prioritization Agent immediately re-evaluates the situation. It may:
Re-rank the remaining queue.
Create a new, higher-priority supplemental task (e.g., "Dispatch engineering team to clear blockage at site INC-2025-001").
Assign multiple, less specialized teams if the single required resource is unavailable.
This continuous cycle allows the system to remain autonomous, learning and adapting its priorities based on ground reality, fulfilling the capstone goal of a dynamic, resilient system.
Evaluation Metrics and Success Criteria
The success of the ResilienceAI capstone will be measured by quantifiable metrics within the simulated environment:
Response Latency: The average time elapsed between an incident report being ingested by the Scout Agent and a resource being dispatched by the Dispatch Agent. Goal: <10 seconds.
Resource Utilization Rate: The percentage of idle resources over the simulation time. A high utilization rate indicates effective prioritization and deployment.
Prioritization Accuracy: Comparing the agent's assigned priority ranking against a baseline human-expert ranking for a set of standardized disaster scenarios.
Adaptability Score: The system's ability to recover and re-plan after a critical resource failure or the introduction of a new, high-urgency incident.
User Interface and Visualization
The front-end will be developed using a lightweight framework (e.g., Streamlit or a single-page HTML/JS application with Tailwind CSS for aesthetics). The interface must provide a clear "pane of glass" for operators:
Real-time Map View: A visual representation of the hot zones, resource locations, and their assigned routes.
Task Queue Log: A list of active, pending, and completed tasks, including the Urgency Score calculated by the Prioritization Agent.
Agent Reasoning Log: A critical feature that displays the internal monologue or reasoning trajectory of the Prioritization Agent (e.g., "Reasoning: Prioritizing INC-2025-003 over INC-2025-001 because the victim count is higher and route accessibility is currently 100%"). This ensures transparency and debuggability.
Capstone Value
This project provides tangible evidence of expertise in advanced AI concepts: Agentic Systems Design, Orchestration and Control Flow, LLM-as-Controller implementation, and the development of mission-critical decision support systems. Furthermore, it delivers a scalable architecture that could potentially be adapted to other complex scheduling problems, such as logistics optimization or factory floor management.
