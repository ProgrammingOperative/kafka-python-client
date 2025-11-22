# Kafka Test Producer & Consumer

This repository contains simple test scripts to continuously produce and consume messages from a Kafka topic in Confluent Cloud.

## Repository Structure

The `consumer.properties` and `producer.properties` files are generated from your Confluent Cloud Terraform outputs. 


Run the following in the `confluent_infr` directory:

```bash
git clone https://github.com/ProgrammingOperative/enterprise-devops-kafka-infra.git
cd enterprise-devops-kafka-infra
terraform init
terraform plan
terraform apply
terraform output -raw resource-ids
```

This will provide the Kafka bootstrap endpoint, API keys, and secrets.

### consumer.properties:

bootstrap.servers → kafka_bootstrap_endpoint

sasl.username → consumer API key (app-consumer)

sasl.password → consumer API secret (app-consumer)

### producer.properties:

bootstrap.servers → kafka_bootstrap_endpoint

sasl.username → producer API key (app-producer)

sasl.password → producer API secret (app-producer)

## Usage
Produce messages to a Kafka topic (e.g., orders) using the producer notebook:

-  Open client_produce.ipynb and execute the cells


Consume messages from the Kafka topic using the consumer notebook:

- pen client_consumer.ipynb and execute the cells


## Notes

Make sure producer.properties and consumer.properties contain the correct API keys and secrets from your Terraform output.

These notebooks are intended for testing and demonstration purposes only.

