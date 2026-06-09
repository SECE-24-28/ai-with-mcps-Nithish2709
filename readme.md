MULTI-AGENT DATA ANALYSIS PIPELINE
==================================

DETAILED OVERVIEW
-----------------
The Multi-Agent Data Analysis Pipeline is a state-of-the-art intelligent automation system designed to eliminate the manual labor associated with data processing. In today's data-driven world, analysts spend countless hours cleaning, formatting, and analyzing raw datasets. This project solves that bottleneck by employing a swarm of specialized Artificial Intelligence agents that work together in a synchronized sequence.

By simply providing a raw CSV dataset, the system automatically routes the data through a series of specialized nodes. It performs comprehensive data validation, intelligent cleaning, deep statistical analysis, and automated visualization, outputting a business-ready Excel report and graphical charts without requiring any manual intervention.


SYSTEM DESCRIPTION
------------------
The system is built on top of the Google Agent Development Kit (ADK) framework and utilizes the Google Gemini Large Language Model as its cognitive engine. 

Instead of relying on a single, monolithic AI model to perform all tasks, this pipeline embraces the "Multi-Agent System" philosophy. The workload is distributed among five distinct agents, each equipped with its own unique set of Python tools, system prompts, and designated responsibilities. This separation of concerns ensures higher accuracy, fewer hallucinations, and more robust code execution.

The pipeline natively supports reading raw CSV files, executing Python scripts in a secure sandbox, generating graphical charts, and assembling multi-sheet Excel files using Pandas.


ARCHITECTURE
------------
The architecture follows a sequential, hierarchical delegation pattern.

1. The Orchestrator Node
The entry point of the system. It receives the user's initial prompt, understands the end goal, and acts as the project manager. It holds the map of all available sub-agents and knows exactly when to trigger them in the correct sequence.

2. The Data Loader Node
Equipped with file input/output tools. Its sole architectural purpose is to ingest the CSV, map the column headers, detect data types (integers, floats, categorical strings), and identify structural issues like missing rows before passing the metadata back to the orchestrator.

3. The Data Cleaner Node
Equipped with Pandas manipulation tools. It receives the metadata and executes targeted scripts to fill missing values, strip whitespace, remove duplicate entries, and normalize text casing. It writes the clean data to a secure temporary file.

4. The Analyst Node
The analytical engine. It reads the cleaned data and performs statistical aggregations, correlation matrix generation, and outlier detection. It generates human-readable business insights based on the mathematical results.

5. The Visualizer Node
The presentation layer. It takes the insights and the clean data to generate PNG graphical charts (trend lines, distribution histograms, comparison bar charts) and compiles everything into a final Excel workbook.


WORKFLOW IN DEPTH
-----------------
Step A: User Input
The user interacts with the ADK Web Interface and submits a prompt containing the path to the raw data file.

Step B: Routing
The Orchestrator receives the request and transfers control to the Data Loader. 

Step C: Processing
The Data Loader creates a data dictionary. The Orchestrator then passes this dictionary to the Data Cleaner. The Data Cleaner scrubs the dataset and saves a "cleaned_data.csv" file to the output directory.

Step D: Analysis and Visualization
The Analyst reads the cleaned data and computes summary statistics. Finally, the Visualizer is invoked to generate PNG files and an "analysis_report.xlsx" file in the output directory. The system then returns a completion message to the user.


SETUP AND DEPLOYMENT
--------------------
Step 1: Obtain a Gemini API Key from Google AI Studio.
Step 2: Create a .env file in the root directory and add: GEMINI_API_KEY=your_key_here
Step 3: Activate your Python virtual environment.
Step 4: Install the required dependencies.
Step 5: Launch the local web server using the command: adk web multi_agent_pipeline
Step 6: Navigate to the local host address in your web browser to interact with the pipeline.