# Real-Time Telecom Customer Churn Prediction 📡
 
A streaming data pipeline that predicts, in real time, which customers of a telecom operator are likely to churn, and displays the results in a web dashboard.
 
Customer data is streamed with **Apache Kafka**, processed and scored by a pre-trained **Gradient-Boosted Trees** model in **Apache Spark Structured Streaming**, stored in **MongoDB**, and visualized in a **Flask** web app. Everything runs in **Docker** containers.
 
> Academic project, Master's in IT Security & Big Data (FST Tanger), 2024.
 
---
 
## 🏗️ Architecture
 
![System architecture](flow_chart.png)
 
1. **Producer** (Python): reads customer records from a CSV file and sends them to the Kafka topic `churn_topic`
2. **Kafka + Zookeeper**: ingest the data stream
3. **Consumer** (PySpark Structured Streaming): reads the stream, cleans the data, and predicts churn with a pre-trained GBT model (Spark MLlib)
4. **MongoDB**: stores the predictions
5. **Flask web app**: displays charts and real-time churn insights
## 🧰 Tech stack
 
| Layer | Technologies |
|---|---|
| Data ingestion | Apache Kafka, Zookeeper (Confluent images) |
| Stream processing & ML | Apache Spark 3.3 (Structured Streaming, MLlib GBT classifier) |
| Storage | MongoDB |
| Web dashboard | Flask, Matplotlib |
| Infrastructure | Docker, Docker Compose |
 
---
 
## 🚀 Getting started
 
### Prerequisites
 
- [Docker](https://www.docker.com/) and Docker Compose
- [Python 3.9+](https://www.python.org/)
- [Git](https://git-scm.com/)
### 1. Clone the repository
 
```bash
git clone https://github.com/Ayoubto/churn-prediction.git
cd churn-prediction/projet_bigdata
```
 
### 2. Install the Python dependencies
 
```bash
pip install -r requirements.txt
```
 
### 3. Start Kafka, Zookeeper, Spark and MongoDB
 
```bash
docker-compose -f Docker_Compose.yml up -d
docker-compose -f Docker_Compose.yml ps   # check that all services are running
```
 
### 4. Create the Kafka topic
 
```bash
docker exec -it kafka2 /bin/bash
kafka-topics --create --topic churn_topic --bootstrap-server localhost:9092
kafka-topics --describe --topic churn_topic --bootstrap-server localhost:9092   # check
exit
```
 
### 5. Copy the files into the containers
 
```bash
# Kafka container: producer script and dataset
docker cp Producer/Producer.py kafka2:/opt/Producer.py
docker cp Producer/churn-bigml-20.csv kafka2:/opt/churn-bigml-20.csv
 
# Spark container: trained model and consumer script
docker cp gbt_model spark2:/opt/bitnami/gbt_model
docker cp Consumer/Consumer.py spark2:/opt/bitnami/spark/Consumer.py
```
 
### 6. Build and run the producer container
 
Make sure the `kafka2` container is running first.
 
```bash
docker build -t churn-producer ./Producer
docker run -it --rm --name churn-producer-container --volumes-from kafka2 churn-producer
```
 
### 7. Start the Kafka producer
 
In a new terminal:
 
```bash
cd Producer
python Producer.py
```
 
### 8. Start the Spark consumer
 
In a new terminal:
 
```bash
cd Consumer
python Consumer.py
```
 
### 9. Run the web dashboard
 
```bash
cd "../Flask project2/Flask project"
python app.py
```
 
---
 
## 📊 Features
 
The dashboard turns the streamed predictions into actionable insights: it shows churn results in real time, helps understand customer behavior, identify customers at risk, and take proactive retention actions.
 
![Web dashboard](web_interface1.jpg)
![Web dashboard](web_interface2.jpg)
 
📄 Full technical report (in French): [Rapport technique.pdf](Rapport%20technique.pdf)
 
---
 
## 👥 Team
 
Built by:
- Abderrazzak EL BOURKADI
- Adnan EL HAYANI
- **Ayoub ET-TOUBI**
- Firdaous BOULBEN

  
Supervised by **Pr. Yasyn EL YUSUFI**.
 
