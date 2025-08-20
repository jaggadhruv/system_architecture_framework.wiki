Welcome to the system_architecture_framework wiki!

# What is a System Architecture Framework?
A system architecture framework is a structured methodology or set of guidelines, principles, models, and tools used to design, document, develop, and manage the architecture of complex systems. It provides a standardized way to organize system components, their relationships, behaviors, and requirements, ensuring consistency, scalability, and alignment with business or operational goals. These frameworks are commonly used in fields like systems engineering, enterprise architecture, software development, and defense systems to handle complexity and facilitate communication among stakeholders.

For instance, in systems engineering, it defines the system's structure and behavior based on requirements. More broadly, it's a prefabricated structure that organizes the system architecture into views or projections, such as business, data, application, and technology layers. Popular examples include:

* **TOGAF (The Open Group Architecture Framework)**: Focuses on enterprise-level architecture, providing iterative processes for aligning IT with business strategy.
* **DoDAF (Department of Defense Architecture Framework)**: Used for military systems, emphasizing data-centric views and analyses.
* **SAF (System Architecture Framework)**: A domain-independent, model-based framework for technical systems using SysML (Systems Modeling Language).
* **Zachman Framework**: A taxonomy-based approach that categorizes architecture into perspectives (e.g., what, how, where) and stakeholder views.

These frameworks help avoid ad-hoc designs, reduce risks, and enable reusability. Unlike simple diagrams, they include processes for iteration, governance, and change management.


# Theory of SAF (System Architecture Framework)# 
The System Architecture Framework (SAF) is a comprehensive, domain-independent, model-based architecture framework specifically designed to support Model-Based Systems Engineering (MBSE) for technical systems. It leverages the Systems Modeling Language (SysML) as its core modeling language, providing a structured, extensible toolbox that helps engineers create consistent, multi-view representations of system architectures. SAF was developed by the SAF Working Group of the German chapter of the International Council on Systems Engineering (GfSE/INCOSE) and draws inspiration from enterprise architecture frameworks like TOGAF or ArchiMate, but it focuses more on the technical engineering level where those frameworks often leave off. It promotes a pragmatic approach to organizing system information through views that address stakeholder concerns, making it easier to introduce MBSE in industry settings.

## 1. Domain-Independence
SAF is designed to be agnostic to specific industries or application areas, allowing it to be applied across diverse technical systems without predefined domain-specific assumptions. This aspect ensures flexibility, as the framework relies on a generic ontology that can be extended with domain-specific elements if needed, promoting reusability and broad adoption in MBSE.
Practical Example: In the FFDS, domain-independence means SAF can model the system without assuming it's exclusively for environmental monitoring—it could equally apply to urban fire detection or industrial hazard systems. For instance, you define generic "Sensor" elements in SysML that represent thermal cameras or smoke detectors, then customize them for forestry (e.g., adding weather-resistant attributes) without altering the core framework. This allows the same SAF model to be reused for a similar system in agriculture, like crop pest detection, by simply extending the ontology with pest-specific sensors.

## 2. Model-Based Approach
At its heart, SAF emphasizes MBSE, where the system architecture is captured through formal models rather than documents or ad-hoc diagrams. This involves using executable, traceable models to simulate behaviors, analyze requirements, and ensure consistency across views, reducing errors and improving collaboration among stakeholders.
Practical Example: For the FFDS, a model-based approach means creating a central SysML model repository where all artifacts (e.g., requirements, behaviors) are linked. Instead of writing a static document describing drone flight paths, you build a parametric diagram in SysML to simulate detection algorithms (e.g., input: sensor data; output: alert probability). If requirements change (e.g., faster response time), the model automatically propagates updates to related views, like updating power consumption calculations for batteries—ensuring the entire architecture remains consistent without manual rework.

## 3. Integration with SysML
SAF is inherently SysML-based, defining stereotypes, naming conventions, and model kinds that extend SysML's capabilities for architecture modeling. It uses SysML diagrams (e.g., block definition, activity, sequence) to realize viewpoints, with tool-specific profiles ensuring compatibility in environments like Cameo Systems Modeler or Enterprise Architect. This integration provides a standardized language for expressing system structure, behavior, and requirements.
Practical Example: In the FFDS, SysML integration allows you to use block definition diagrams to define system components (e.g., a "Detection Sensor" block with ports for data output). SAF extends this with stereotypes like <<operationalcontext>> to specify environmental interactions. For instance, a sequence diagram models the interaction where a drone (actor) detects smoke and alerts a control center—using SysML's message flows to simulate timing, which can be validated through model execution to ensure the system meets latency requirements (e.g., alert within 30 seconds).</operationalcontext>

## 4. Structured Grid Organization (Domains and Aspects)
SAF's core structure is a grid that organizes the framework into Domains (abstraction layers) and Aspects (concern areas), creating a systematic way to address system complexity. This grid ensures comprehensive coverage without overlap.

### Domains: These represent progressive abstraction levels from high-level operations to detailed implementation.

*** Common Domain**: Shared elements across all domains, like general concepts or rules.
Practical Example: In FFDS, this includes defining universal units (e.g., temperature in Celsius) used in all models, ensuring consistency when a sensor reading in the Operational Domain feeds into Physical Domain calculations.
* **Operational Domain**: Focuses on the system's mission, users, and environment.
Practical Example: For FFDS, model the operational context, like how rangers (users) interact with alerts via a mobile app, using an activity diagram to show workflows from detection to response.
* **Functional Domain**: Describes what the system does, independent of technology.
Practical Example: Define functions like "Detect Heat Signature" as black-box operations in a functional decomposition diagram, without specifying if it's via infrared or AI—allowing later tech choices.
* **Logical Domain**: Maps functions to logical components and interfaces.
Practical Example: In FFDS, link the "Detect" function to logical blocks like "Data Processor," using internal block diagrams to show data flows between software modules.
* **Physical Domain**: Details hardware, software, and deployment.
Practical Example: Specify physical elements like drone hardware (e.g., battery specs) in a block definition diagram, including interfaces for wireless communication.
* **SAF Development Domain**: Meta-level for extending SAF itself.
Practical Example: If FFDS needs a custom "Eco-Sensor" stereotype, use this domain to define and integrate it into the SAF ontology for future reuse.











