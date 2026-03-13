                   Daily Weather Tracker

Project Description

Daily Weather Tracker is an automated UiPath RPA solution designed to monitor and record the daily temperature, humidity, and wind speed of Tirunelveli.
The bot operates using a Time Trigger, enabling it to run automatically every day without manual intervention. It collects weather data from the web, processes it into a structured format, and stores it in Excel for continuous tracking and historical analysis.
This project demonstrates real-world automation concepts including scheduling, web scraping, data manipulation, and structured reporting.
________________________________________

Features

	Automatically runs using Time Trigger (Daily Execution)

	Tracks Temperature

	Tracks Humidity

	Tracks Wind Speed

	Captures Current Date and Time

	Opens browser using Use Application/Browser

	Searches weather using automated text input

	Extracts data using Get Text activity

	Builds and maintains a structured DataTable

	 Uses Add Data Row for data insertion

	Appends records into Excel for historical tracking

	Fully automated end-to-end workflow
________________________________________

Technologies Used

	UiPath Studio

	UiPath Time Trigger (Orchestrator Scheduling)

	Web Automation

	DataTable Management

	Excel Automation

	DateTime Functions (DateTime.Now)

	Browser Automation Activities

	Structured RPA Workflow Design
________________________________________

How It Works

	The process is scheduled using a Time Trigger, ensuring daily automatic execution.

	The bot launches the browser using Use Application/Browser.

	It searches for "Tirunelveli temperature".

	Weather details are extracted using Get Text activities.

	The system captures the current date and time using DateTime.Now.ToString.

	A DataTable is created to structure the collected data.

	The extracted values are added using Add Data Row.

	The updated data is appended to an Excel file for continuous tracking and reporting.
