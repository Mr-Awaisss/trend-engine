Real-Time Social Media Trend Detection Engine[1]
This project implements a high-throughput data pipeline to detect trending hashtags and topics from social media in real-time.[1] We use Apache Kafka for ingestion, Apache Flink for windowed stream processing, Redis for a live leaderboard, Cassandra for historical analysis, and Grafana for visualization.[2]
🚀 Development Environment: Google Antigravity
This project is developed using Google Antigravity.[2]
Mode: Planning Mode (for architectural design).[2]
Tooling: We will use the agy CLI and Antigravity's Agent Manager to orchestrate multiple sub-agents (e.g., a "Data Engineer Agent" for Flink and a "DevOps Agent" for Docker/Kafka).[1]
📂 Phase 0: Data Acquisition (Bluesky Dataset)
We will use the Bluesky Firehose Dataset (approx. 5 million posts, ~3.5GB).
Step 1: Initialize Project in Antigravity
Open your terminal and run:
code
Bash
mkdir trend-engine && cd trend-engine
agy . # Opens the project in Antigravity IDE
Step 2: Task the Agent to Fetch Data
Open the Agent Side Panel and prompt:
"Download the Roronotalt/bluesky dataset from Hugging Face (5 million posts, ~3GB). Write a Python script to stream this local JSON/Parquet file into a Kafka topic named social-firehose to simulate a real-time stream."
Antigravity Artifacts: The agent will produce download_data.py and kafka_producer.py.[2]
🛠 Implementation Phases
Phase 1: Infrastructure & Ingestion (Kafka)
Goal: Set up the message backbone and verify data flow.
Task: Create a docker-compose.yml that initializes Zookeeper, Kafka, Redis, and Cassandra.[1]
Antigravity Workflow:
Use Manager View to spawn a "DevOps Agent."[2]
Prompt: "Generate a Docker Compose file for a data engineering stack including Kafka, Redis, and Cassandra. Ensure Kafka has a topic social-firehose with 3 partitions."
Verification: Use the agent to run docker-compose up and verify the kafka_producer.py is successfully sending messages.
GitHub Push:
code
Bash
git add .
git commit -m "Phase 1: Infrastructure setup with Docker and Kafka Ingestion"
git push origin main
[1]
Phase 2: Stream Processing (Apache Flink)
Goal: Implement sliding window aggregations to find trends.
Task: Write a Flink (PyFlink or Java) job that consumes from Kafka.
Window Logic:
Sliding Window: 5 minutes length, sliding every 30 seconds.[2]
Aggregations: Count occurrences of hashtags and entities.
Antigravity Workflow:
Use Planning Mode to design the Flink schema.[2]
Prompt: "Create a PyFlink application that reads JSON from Kafka, extracts hashtags, and uses a sliding window of 5 minutes to count the top 10 most frequent hashtags every 30 seconds."
GitHub Push:
code
Bash
git add .
git commit -m "Phase 2: Flink stream processing with sliding window logic"
git push origin main
[2]
Phase 3: Storage & State Management (Redis + Cassandra)
Goal: Serve the leaderboard and store history.
Task:
Redis: Store the "Top 10" results in a Sorted Set (ZSET) for the live 30-second leaderboard.
Cassandra: Sink every window result into Cassandra for long-term "Trend History" analytics.[2]
Antigravity Workflow:
Prompt: "Update the Flink job to sink results into Redis (key: trending_now) for the leaderboard and into Cassandra (table: trend_history) for persistence. Provide the Cassandra schema definition (CQL)."
GitHub Push:
code
Bash
git add .
git commit -m "Phase 3: Integration with Redis (leaderboard) and Cassandra (history)"
git push origin main
Phase 4: Visualization (Grafana)
Goal: Create a live dashboard.[1][2]
Task: Connect Grafana to Redis (using the Redis Data Source) and Cassandra.
Antigravity Workflow:
Prompt: "Generate a Grafana dashboard JSON configuration. It should feature a Bar Chart for the live Redis leaderboard and a Time Series graph for Cassandra trend history. Configure it to refresh every 30 seconds."
Verification: Open the browser via the Antigravity Browser Agent to view the live dashboard and record a session for the README.
GitHub Push:
code
Bash
git add .
git commit -m "Phase 4: Grafana dashboard and project completion"
git push origin main
📊 Final Goal Checklist

Real-time Ingestion: >2GB dataset streaming via Kafka.

Processing: Sliding windows correctly identifying trends.

Leaderboard: Redis ZSET updating every 30 seconds.

Persistence: Cassandra storing historical trend spikes.[2]

Visuals: Grafana displaying live "Social Heatmaps."[2]
📖 How to Run
Clone this repo: git clone <your-repo-url>[2]
Install Antigravity CLI: npm install -g @google/antigravity (ensure you have access to Gemini 3.1).[2]
Run docker-compose up -d.[2]
Run python scripts/download_data.py.[2]
Run python scripts/kafka_producer.py.[2]
Start the Flink Job: flink run -py scripts/flink_processor.py.[2]