# BD25_Project_M8_A

## Sentiment Analysis of Reddit comments

## Code structure

```angular2html
project-root/
├── src/                        # Core application logic
│   ├── data_ingestion/         # Data ingestion logic & Flink jobs
│   │                           # (for more details see data_ingestion/README.md)
│   │
│   ├── stream_processing/      # Processing logic for comments
│   └── model/                  # Model training and inference
│
├── frontend/                   # Frontend application
├── backend/                    # Backend application
│
├── data/                       #Reddit comment data & model files
│
├── docker/                     #Dockerfiles
│
├── terraform/
│
└── README.md                   # Project documentation

```

## Cloud Infrastructure Access & Deployment

The cloud infrastructure is fully provisioned and ready for use. To access the deployed environment, please follow these steps:

1. **Connect to the Azure Virtual Machine**

   You will need the private SSH key and the public IP address, **which can be obtained from the development team via Email**. Use the following command to establish an SSH connection:

   ```sh
   ssh -i ./.ssh/id_rsa azureuser@52.224.0.84 # current command with the correct IP address
   ```

2. **Start the Docker Services**

   Once connected to the VM, initialize all required containers by running:

   ```sh
   docker compose up -d --build
   ```

This will launch all necessary services, including Kafka, Flink, and supporting components, as defined in the Docker Compose configuration.

3. **Call the service**:
   to call the service call the following link ``http://52.224.0.84:5173`` in the browser and type 2 keywords as described in [here](./frontend/README.md). The sentiment analysis results will be displayed as a graph, with timestamps on the x-axis and sentiment levels on the y.


## Usage of the application

## Kafka & Flink infrastructure overview
If you want more details, go to [data_ingestion/README.md](./src/data_ingestion/README.md).

**Architecture:**
```
Reddit Data → Kafka → Text Cleaning → Sentiment Analysis → Keyword Aggregation
                 ↓                          ↑
                Model Retraining -----------|
```

**Access Points:**
- Flink Dashboard: http://52.224.0.84:8081
- Kafka UI: http://52.224.0.84:9021

**Key Topics:**

| Topic                     | Purpose                                |
|---------------------------|----------------------------------------|
| `raw-reddit-comments`     | Raw Reddit comment data from producer  |
| `cleaned-reddit-comments` | Preprocessed comments (cleaning stage) |
| `labeled-reddit-comments` | Comments with sentiment labels         |
| `keyword_requests`        | User keyword analysis requests         |
| `keyword_responses`       | Sentiment analysis results             |
