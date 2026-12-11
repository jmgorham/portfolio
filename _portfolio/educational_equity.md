---
title: "Equity in Education: An Explorative Analytics Dashboard"
excerpt: "Custom-built web application to encourage curious exploration of educational equity data."
tools: [ "PostgreSQL", "Python", "Plotly Dash" ]
header:
  teaser: /assets/images/dashboard_screenshot.png
layout: archive
classes: wide
author_profile: true
sidebar:
order: 0
---

This is a custom-built analytical solution using the Plotly Dash framework in Python with a PostgreSQL database. Using <a href="https://data.nysed.gov/" target="_blank">open data</a> from the New York State Education Department, I developed a dashboard for exploring questions about equity in high school graduation rate outcomes across New York State school districts. 

The live application is available at <a href="https://equity-in-education.plotly.app/" target="_blank">equity-in-education.plotly.app</a>. Please note that the server may take a few moments to load.

Additionally, the public GitHub repository is available <a href="https://github.com/jmgorham/capstone" target="_blank">here</a>.

![Screenshot of full Equity in Education dashboard]({{ site.url }}{{ site.baseurl }}/assets/images/dashboard_full_view.png){: .full}

I developed this application by iteratively enhancing a prior project in which I built a simple Dash app for interacting with animal rescue data. I implemented enhancements in three categories: Software Design and Engineering, Algorithms and Data Structures, and Databases. Through this process, I produced an initial code review, narrative reflections accompanying each enhancement, and a final professional self-assessment. Expand the sections below to view each of these supporting elements.

<details markdown="1">
<summary><b>Professional Self-Assessment</b></summary>

I have a dual background in statistics and technology, with a Bachelor’s in Mathematics from the University of Arizona and a Bachelor’s in Computer Science from Southern New Hampshire University. These two interests naturally intersect at data analytics, where they have given me a strong foundation in both analytical methods and the tools to apply them in a digital environment. In my professional experience as a Business Intelligence Analyst Intern at Velera, I developed my skills in applying these analytical tools to a business context, interpreting data into strategic insights, and communicating effectively with analytics.

I bring a deep personal curiosity to my work as a data analyst. Analytics, at its core, is a practice of iteratively asking and answering questions. There are questions to be asked about the business context, patterns in the data, and the implications as to why a result matters, with each answer giving way to more potential questions. My curious approach pushes me to look deeper into the data, challenge my assumptions, and continually learn as I strive to further subject matter expertise in both an analytical business context and analytical tools and techniques. 

In this project, I developed a Dash app to encourage curious, open-ended exploration of educational data from the New York State Education Department, with a focus on equity in graduation rate outcomes across demographic subgroups. This project demonstrates my skills in building clear, effective, user-friendly dashboards including filters, KPI tiles, and data visualizations to answer specific analytical questions, as well as mastery in core analytical technologies including PostgreSQL and several Python data libraries. 

Further, this project demonstrates the ways in which my technical expertise sets me apart. My background in software development allows me to build custom analytical solutions integrating databases with interactive dashboards, with a focus on performance and security needs throughout. I am able to quickly and confidently learn new tools as required to meet an analytical need, and when a tool breaks or behaves unexpectedly, I am able to investigate the root causes of errors and apply robust fixes. This depth of technical expertise expands the scope of what is possible for me as an analytical professional.

Specifically, my project is aligned with the following core outcomes:
* **Building collaborative environments:** I built a dashboard application that encourages collaborative data-driven decision-making in analytics and a well-documented GitHub repository that encourages collaborative analytical development.
* **Professional communication:** I communicate data effectively through intentionally designed dashboard elements and data visualizations, and further communicate effectively about analytical projects through code reviews and written narrative reflections.
* **Designing computing solutions:** throughout development, I evaluated tradeoffs in different tools and approaches. I designed algorithms and data structures for building a network of school districts and iteratively tweaked my approach to improve performance.
* **Using innovative techniques:** I applied the unsupervised machine learning model K-Nearest Neighbors to explore an analytical question about graduation rate equity across similar school districts, and I developed complex SQL queries to answer specific questions about the data.
* **Security mindset:** I continually secured the data environment by handling database secrets in environment variables, treating inputs as untrusted data with input validation using whitelists, and utilizing secure parameterized SQL queries.

</details>

<details markdown="1">
<summary><b>Informal Code Review</b></summary>

Before implementing enhancements on this project, I produced a code review in which I discussed the current state of the original artifact I chose to develop and my plans for the project. This video is included below. Note that the code review video is approximately 35 minutes in length.

<iframe width="560" height="315" src="https://www.youtube.com/embed/t8jqbZ72H-8?si=kixG9F32aoPgoQ5K" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>

</details>

<details markdown="1">
<summary><b>Narrative: Software Design and Engineering</b></summary>

This milestone enhanced an artifact from CS 340: Client/Server Development. This original artifact was a Dash app built with Python and MongoDB to explore data on shelter animals eligible to train for search-and-rescue roles. In accordance with my goal of developing a capstone project focused on data analysis, I chose to transform this original artifact into an end-to-end analytics project artifact across all three enhancements. The completed capstone project will be a Dash app exploring complex analytical questions about equity in educational outcomes. 	

For this week, I focused on the enhancement category of Software Design and Engineering. My planned enhancements were as follows:
* Add UI components that go far beyond the complexity of the original artifact, including additional data visualization elements and enhanced interactivity.
* Design compelling, interactive data visualizations that answer analytical questions.
* Implement a clear project structure with modular design and separation of concerns.

I successfully completed these three enhancements. The specific changes I implemented this week include the following:
* Refactored the existing artifact into a modular project structure with separation of concerns.
* Repurposed the original artifact from a dashboard to explore service animal data to a dashboard to explore educational equity data, with components relevant to the new context.
* Created a module sample_data.py to generate random sample data to utilize during development until the application is connected to the final database with real-world data.
* Designed the UI for the application, including UI components, interactive filters, and interactive data visualizations, a responsive HTML layout, and custom CSS styling.
* Enhanced application logic for data visualizations, calculations, callbacks, and appropriate handling of errors and edge cases.
* Used Python utilities pip-audit and bandit to audit dependencies for security vulnerabilities and scan code for security anti-patterns.

Two screenshots are included below to illustrate the current state and capabilities of the application. The three KPI tiles and three data visualizations update dynamically according to the selected filters in the sidebar. The options presented in the filters are determined from the sourced data file. Hover text and tooltips provide additional information on graphs and KPI tiles, including definitions to clearly communicate what is being measured and how it is calculated. Additionally, clicking on a node in the bottom network graph (with each node representing a school district) changes the selected school district in the filters.

![Screenshot of top of application for Enhancement One]({{ site.url }}{{ site.baseurl }}/assets/images/narratives_image1.png){: .full}

![Screenshot of bottom of application for Enhancement One]({{ site.url }}{{ site.baseurl }}/assets/images/narratives_image2.png){: .full}

Note that these current features are largely illustrative as the data is synthetic and randomly generated. Additionally, the logic for the school district network graph has not been implemented, so the positions of the nodes and edges displayed are randomly generated. The currently-displayed numbers and visualizations may not be fully representative of how the data will appear in the final state after connecting to a database with real-world data and implementing the data structures and algorithms required for the network logic.

Some skills I successfully demonstrated this week include the following:
* Building a responsive, user-friendly UI to meet a business need, including exceptional attention to detail in building a cohesive and visually-appealing interface.
* Communicating data effectively through a user-facing dashboard and data visualizations.
* Expertise in Python and core Python packages for working with data, including the Pandas library for manipulating datasets, the Plotly library for building interactive data visualizations, and the Dash framework for building data applications.

In these enhancements, I planned to address three course outcomes. The table below indicates how these outcomes were met and any relevant updates to my plans to demonstrate all five course outcomes.

| Course Outcome | Evidence and Notes |
| :---- | :---- |
| Outcome 1: Employ strategies for building collaborative environments that enable diverse audiences to support organizational decision making in the field of computer science | By building a project with strong modular design, separation of concerns, adherence to PEP8 style guidelines, and documentation using docstrings for all modules and functions, I designed an environment in which engineers could succeed in collaborating. In building my UI, I consistently focused on clarity of intent and how each design element communicated to users. When designing data visualizations, I clearly labeled elements of the data. I added descriptive titles, subtitles, and labels, including notes about how elements were defined or calculated. Tooltips and hover text provide additional descriptive information. This creates an environment that supports diverse audiences in making decisions with data and analytics. |
| Outcome 2: Design, develop, and deliver professional-quality oral, written, and visual communications that are coherent, technically sound, and appropriately adapted to specific audiences and contexts  | The data elements of the dashboard, including KPI tiles and data visualizations, clearly and professionally communicate data to an analytical audience. Best practices in data visualization are applied. Labels and hover text clearly define elements of the data. Consistent visual styling and attention to detail adds an additional level of professionalism to these data elements. The focus of all data elements on a single analytical question supports effective communication with data. |
| Outcome 5: Develop a security mindset that anticipates adversarial exploits in software architecture and designs to expose potential vulnerabilities, mitigate design flaws, and ensure privacy and enhanced security of data and resources  | I utilized Python tools (pip-audit and bandit) to audit my project for vulnerabilities in dependencies and security anti-patterns. I carefully reviewed the results of these audits to confirm that the project does not contain significant vulnerability concerns. My original plan for this course outcome included implementing input validation, parameterized SQL queries, and secure handling of database secrets in Enhancement One. However, I have not yet connected my application to a database, so none of these elements have been implemented yet. I plan to demonstrate this course outcome in these same ways during Enhancement Three: Databases. |

One challenge I faced this week was unexpected behavior when working with the object-oriented data visualization library Plotly. I noticed that when I changed filters for a graph, sometimes grid lines would fail to render even though they had prior to the change. This seemed to occur somewhat at random, with certain grid lines visible on the graph while others were invisible. After spending over an hour working to solve this, I decided on a workaround approach where I manually added horizontal or vertical lines to the graphs as needed instead of relying on automatic gridlines.

A core point of reflection this week centers around the importance of details when building professional dashboards. I noticed repeatedly that intentionality in my design choices, including layout, colors, and typography, made a significant difference in the final appearance of the application. These details, though they felt small in the moment, help the UI feel more professional and polished. The resultant cohesive appearance makes the dashboard easier to navigate, read, understand, and interpret.

Some elements I developed this week will require further adjustments in the coming weeks. Notably, the app layout is not fully responsive. I need to continue to work to ensure that the grid layout remains consistent across different screen sizes and that data visualizations are always legible. I plan to further adjust the appearance of the bottommost data visualization as I implement the logic for the network of school districts next week. Finally, some functions I implemented this week may need to be refactored when I implement the full database with real-world data, as the structure of this data may not exactly match the structure I assumed this week. The modular design of the artifact as it currently stands should make any such changes simple to implement.

</details>

<details markdown="1">
<summary><b>Narrative: Algorithms and Data Structures</b></summary>

This milestone enhanced an artifact from CS 340: Client/Server Development. This original artifact was a Dash app built with Python and MongoDB to explore data on shelter animals eligible to train for search-and-rescue roles. In accordance with my goal of developing a capstone project focused on data analysis, I chose to transform this original artifact into an end-to-end analytics project artifact across all three enhancements. The completed capstone project will be a Dash app exploring complex analytical questions about equity in educational outcomes. In prior weeks, I redesigned the interface for the application using synthetic data.	

For this week, I focused on the enhancement category of Algorithms and Data Structures. My planned enhancements were as follows:
* Implement an adjacency list graph data structure.
* Implement an algorithm to calculate the most similar districts to any given district using k-nearest neighbors (KNN).
* Visualize an adjacency list graph data structure.

I successfully completed these three enhancements. The specific changes I implemented this week include the following:
* Developed a Python class to implement a weighted, undirected adjacency list graph data structure.
* Implemented class methods for adding vertices and edges to an adjacency list graph and accessing the stored data.
* Implemented a function for preprocessing data on school districts and fitting an unsupervised k-nearest neighbors (KNN) machine learning model to the data in order to calculate Euclidean distances between data points and determine the k nearest neighbors for each point.
* Implemented a function to populate an adjacency list graph using the output of a KNN model.
* Improved the existing data visualization of the network of similar school districts by determining each node’s positions according to adjacency list graph data and edge weights.
* Improved hover text on the network data visualization by displaying values of relevant school district characteristics used within the network calculations.
* Documented algorithmic time complexity for all non-trivial functions, including functions implemented during this enhancement as well as existing functions.

Additionally, I refined and improved upon my work from previous weeks by implementing the following specific changes:
* Fixing typos and minor issues with inconsistent formatting.
* Improving the responsiveness of the layout by ensuring columns in the same row will always be an equal height and text wrapping will break words as necessary.

The screenshot below shows the updated network data visualization. Prior to these enhancements, this visualization was fully randomly generated. Currently, randomly-generated data on school districts is used to populate an adjacency list graph using KNN and edge weights are used to determine the positions of each school district in the visualization. 

![Screenshot of district network visualization for Enhancement Two]({{ site.url }}{{ site.baseurl }}/assets/images/narratives_image3.png){: .full}

The AdjacencyListGraph class allows for efficient algorithms by using two Python dictionaries to store internal data. dictionaries allow for O(1) lookups and insertions, which are important in this context. One dict maps edges to edge weights, where each edge is represented as a tuple of two vertices. Vertices are represented as strings that uniquely identify vertices, such as a school district’s name. The second dict maps vertices to dictionaries containing metadata about the vertices. This metadata can include the values used in the KNN calculations so that they can be accessed when building the visualization of the graph. 

The algorithm to populate an AdjacencyListGraph instance using school district data runs in O(NlogN) time. Specifically, training the KNN model has a time complexity of O(D * NlogN) where N is the number of rows in the dataset and D is the dimensionality of the data or the number of columns. Other components of the algorithm, such as transforming the data for machine learning analysis and looping through edges to add them to the AdjacencyListGraph instance, run in O(N). Since the number of columns in the datasets used are constant in implementation, the asymptotic time complexity of the complete algorithm is logarithmic time O(NlogN). In practice, both the dimensionality of data and the choice of k will impact the runtime of the algorithm. 

When analyzing the computational complexity of other algorithms I previously implemented in the project, I identified a possible bottleneck in the code to visualize the graph. My current implementation uses the NetworkX function spring_layout to determine optimal (x, y) positions for each vertex. This algorithm uses a physics force simulation with edge weights that runs in O(V2 + E) time for V vertices and E edges. In context, this is equivalent to O(N2) time for N rows of data or N school districts. While this is an inefficient solution, it allows for a highly precise and visually appealing visualization and network layout. If this becomes a significant performance bottleneck when working with a larger volume of real-world school district data, I may replace the spring_layout function with a more efficient but less precise algorithm for generating a graph layout.

Some skills I successfully demonstrated this week include the following:
* Implementing machine learning solutions to answer analytical questions.
* Utilizing object-oriented programming principles and custom data structures to effectively implement advanced analytics solutions.
* Evaluating tradeoffs between various analytical methods and computational algorithms.
* Expertise in Python and core Python packages for working with data, including the Pandas library for manipulating datasets and the Scikit-Learn library for machine learning.

In these enhancements, I planned to address two course outcomes. The table below indicates how these outcomes were met. In addition to these two course outcomes, I fully demonstrated two course outcomes in the prior week and plan to demonstrate the fifth and final course outcome in the following week.

| Course Outcome | Evidence and Notes |
| :---- | :---- |
| Outcome 3: Design and evaluate computing solutions that solve a given problem using algorithmic principles and computer science practices and standards appropriate to its solution, while managing the trade-offs involved in design choices | I designed a data structure to assist in answering analytical questions about similar school districts using a Python class for a weighted, undirected adjacency list graph. I developed algorithms to populate an adjacency list graph using a k-nearest neighbors (KNN) model. This demonstrates effective use of data structures and algorithms to solve a problem in advanced analytics. I carefully considered how best to represent internal class data to optimize related algorithms. Additionally, I performed time complexity analysis on all non-trivial algorithms in the project and noted a tradeoff where an inefficient algorithm in visualizing the adjacency list graph provided valuable analytical insight but could be replaced with a more efficient but less precise algorithm. |
| Outcome 4: Demonstrate an ability to use well-founded and innovative techniques, skills, and tools in computing practices for the purpose of implementing computer solutions that deliver value and accomplish industry-specific goals | I effectively utilized advanced analytical techniques using machine learning. The goal was to answer whether school districts with similar characteristics have similar outcomes. Applying a k-nearest neighbors model is an appropriate methodology for determining how similar a school district is to another district. Creating an adjacency list graph from this school district data and visualizing it as a 2D network furthers the goal of comparing similar districts. This approach involving advanced analytical technique delivers value in answering a specific analytical question and accomplishes a goal specific to the data analysis field and educational equity industry context. |

When designing the data structures and algorithms in this enhancement, I learned to focus on what was required by my specific use case. One challenge I faced was deciding how to represent data within my AdjacencyListGraph class, and I refactored this multiple times before I was satisfied with the class. I was most successful when I focused on how the data needed to be represented in order to be passed to a NetworkX Graph object to build the final data visualization. This allowed me to work backwards and identify efficient ways to create and store this data.

</details>

<details markdown="1">
<summary><b>Narrative: Databases</b></summary>

This milestone enhanced an artifact from CS 340: Client/Server Development. This original artifact was a Dash app built with Python and MongoDB to explore data on shelter animals eligible to train for search-and-rescue roles. In accordance with my goal of developing a capstone project focused on data analysis, I chose to transform this original artifact into an end-to-end analytics project artifact across all three enhancements. The completed capstone project will be a Dash app exploring complex analytical questions about equity in educational outcomes. In prior weeks, I redesigned the interface for the application and implemented algorithms for connecting similar school districts in an adjacency list graph using synthetic data.	

For this week, I focused on the enhancement category of Databases. My planned enhancements were as follows:
* Refactor the application’s database layer from MongoDB to PostgreSQL.
* Develop an ETL (Extract, Transform, Load) script to import raw data into the database.
* Write SQL queries to answer specific analytical questions relevant to the application context.

I successfully completed these three enhancements. The specific changes I implemented this week include the following:
* Implemented an ETL script to be run once which completes an initial batch load of source data into the target database.
* Developed modules for ETL functionality, including modules for extract, transform, load, and validate tasks.
* Designed a relational database schema appropriate for the data and analytical context.
* Refactored existing functions that previously utilized sample synthetic data to instead read real-world data from the database.
* Implemented a module queries.py containing complex SQL read (SELECT) queries for specific analytical use cases, bringing business logic closer to the data layer.

The ETL script creates and populates two database tables: one for graduation rates data, and one for school district characteristics data. These tables are structured similarly to the randomly-generated sample tables used when building the core application functionality. The script executes a separate ETL pipeline for each table. The pipeline for graduation rate data is simple, with data extracted from Microsoft Access Database files (.mdb) containing raw grad rate data. The pipeline for district data is more complex. Since data is collected from several different MDB files to create this table, the pipeline contains several sub-pipelines, one for each data type, which write processed data to intermediate CSV files. The pipeline then extracts data from the CSV files to transform and load to the target database.

In total, 28 raw data files are used, all available as free, public downloads from the New York State Education Department. The data used includes the downloads for “Graduation Rate Database”, “Student and Educator Database”, “Report Card Database”, and “Enrollment Database” for the seven years from the 2018-19 school year through the 2024-25 school year.

Each component ETL pipeline contains four steps: extract, transform, validate, and load. Each step is contained within a separate Python module (e.g. extract.py). The extract step reads data from the Microsoft Access Database files using the pyodbc module to read data and the pandas library to format data as DataFrame objects. The transform step performs relevant data cleaning, calculations, and restructuring of the data. The validate step is added to perform data validation that confirms whether the transformed data adheres to expected schema, constraints, and standards for data quality. Finally, the load step writes the transformed and validated data to intermediate CSV files or PostgreSQL database tables using the psycopg module. Since this process can be lengthy, the script includes console logging to indicate progress.

After I had fully developed and executed the ETL pipeline to initialize my PostgreSQL database, I began refactoring all dashboard elements to rely on real-world data from the database rather than synthetic sample data. This includes the interactive UI filter components, KPI tiles, and data visualizations. I developed task-specific SQL queries in a module queries.py to read data in the exact format needed for each application element. This brings the business logic of data calculations closer to the data layer. When dashboard elements are initialized or updated using callbacks, the relevant query function is called. These functions use a global database connection to execute SQL queries against the database and return the appropriate data to the application.

The screenshots below show the current state of the application, with dashboard elements displaying real-world data.

![Screenshot of top of application for Enhancement Three]({{ site.url }}{{ site.baseurl }}/assets/images/narratives_image4.png){: .full}

![Screenshot of bottom of application for Enhancement Three]({{ site.url }}{{ site.baseurl }}/assets/images/narratives_image5.png){: .full}

Some skills I successfully demonstrated this week include the following:
* Reading data from a variety of sources, including SQL databases, CSV files, and Microsoft Access databases.
* Cleansing, wrangling, and transforming raw data to prepare it for analysis.
* Merging and joining data from multiple sources.
* Performing robust data validation to uphold high standards of data quality.
* Designing relational database schema for analytics use cases.
* Effectively loading data into a PostgreSQL database using Python and the Psycopg3 library.
* Expertise in SQL and advanced SQL techniques including complex joins, subqueries, conditional CASE statements, complex aggregations, CTEs (common table expressions), and window functions.

In these enhancements, I planned to address three course outcomes. The table below indicates how these outcomes were met. The two outcomes not demonstrated in this module’s enhancements have been previously demonstrated in the prior two enhancement categories.

| Course Outcome | Evidence and Notes |
| :---- | :---- |
| Outcome 3: Design and evaluate computing solutions that solve a given problem using algorithmic principles and computer science practices and standards appropriate to its solution, while managing the trade-offs involved in design choices | I weighed the tradeoffs of migrating from MongoDB to PostgreSQL. This involved considering which database solution was most appropriate for the analytical context. This database migration required refactoring some aspects of the application, including aspects relating to data schema and queries, in order to implement computing solutions appropriate for the chosen database. |
| Outcome 4: Demonstrate an ability to use well-founded and innovative techniques, skills, and tools in computing practices for the purpose of implementing computer solutions that deliver value and accomplish industry-specific goals | I demonstrated well-founded data engineering skills in my development of a robust ETL script capable of batch uploading data from several raw data files into the database. The ETL script includes an additional data validation step to ensure high standards of data quality are upheld, a core goal within analytics. Additionally, I demonstrated advanced skills in SQL, including writing SQL queries to answer complex analytical questions. This relates to an industry-specific goal of utilizing SQL and database technologies to answer questions about data and produce value through analytical insights. |
| Outcome 5: Develop a security mindset that anticipates adversarial exploits in software architecture and designs to expose potential vulnerabilities, mitigate design flaws, and ensure privacy and enhanced security of data and resources | I secured my database by utilizing environment variables to manage database credentials and secrets. My application design anticipates adversarial exploits through SQL injection. Accordingly, all SQL queries throughout the application are parameterized according to industry standard security practices, and all inputs from the application UI are treated as untrusted data using robust input validation. These approaches mitigate database vulnerabilities and ensure enhanced application and data security. |

I had never previously written a full ETL script, so I learned quite a bit about the process and the steps required, including how to read from a Microsoft Access Database file. One of the greatest challenges of this script was determining what transformations were required. I needed to first explore the data in each data source in order to see what relevant data was available and how it was structured. This allowed me to then determine how to process the data and how to structure the target database.

Overall, this enhancement was rewarding to implement, as it brings together all the work I have completed on this artifact to a satisfying conclusion. The features that I implemented in Enhancement One and expanded upon in Enhancement Two are now more fully complete, utilizing real-world data and thus capable of providing meaningful real-world data insights.

</details>