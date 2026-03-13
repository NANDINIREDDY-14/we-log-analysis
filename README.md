# Web Log Analysis for Threat Detection

## Project Overview

This project analyzes web server logs to detect possible cyber threats such as SQL Injection and Brute Force login attempts. It uses the ELK Stack to process, store, and visualize log data.

## Technologies Used

* Elasticsearch
* Logstash
* Kibana
* Docker

## Project Architecture

Web Logs → Logstash → Elasticsearch → Kibana

1. Log files are collected from the web server.
2. Logstash processes the logs and applies SIEM rules to detect threats.
3. Elasticsearch stores the processed log data.
4. Kibana visualizes the logs using dashboards.

## File Structure

web-log-threat-detection
│
├── docker-compose.yml
├── logstash.conf
├── sample_logs.log
├── siem_rules.txt
└── README.md

### File Descriptions

**docker-compose.yml**
Used to run Elasticsearch, Logstash, and Kibana containers using Docker.

**logstash.conf**
Contains the Logstash pipeline configuration. It reads log files, parses them, and applies rules to detect suspicious activities.

**sample_logs.log**
Contains sample web server logs used for testing and demonstration.

**siem_rules.txt**
Defines the detection rules used to identify attacks such as SQL Injection and Brute Force.

**README.md**
Provides documentation about the project.

## Threat Detection

The system detects the following threats:

* SQL Injection Attempts
* Brute Force Login Attempts
* Normal Web Requests

## How to Run the Project

1. Install Docker and Docker Compose.
2. Navigate to the project folder.

Run the following command:

docker compose up

3. Open Kibana in the browser:

http://localhost:5601

4. Create a data view using the index:

web-logs

5. Use Kibana dashboards to visualize the detected threats.

## Future Improvements

* Detect Cross-Site Scripting (XSS) attacks
* Implement real-time alert notifications
* Add machine learning for anomaly detection

## Conclusion

This project demonstrates how web server logs can be analyzed to detect potential security threats using the ELK Stack. It helps security teams monitor attacks and improve system security.
