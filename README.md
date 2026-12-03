# bedrock-agentcore-booking-agent

A tool-calling agent built with the Strands Agents SDK on Amazon Bedrock and deployed to
Amazon Bedrock AgentCore Runtime. It answers questions from a knowledge base and handles
bookings through DynamoDB-backed tools, using a restaurant-reservation scenario.

Built during an AWS hands-on workshop (2026), working from the workshop's reference code:
[aws-samples/amazon-bedrock-workshop](https://github.com/aws-samples/amazon-bedrock-workshop)

## Architecture

    User → AgentCore Runtime → Strands agent → Bedrock model
                                    ├─ Bedrock Knowledge Base (RAG) → grounded answers
                                    └─ booking tools → DynamoDB

- **Agent:** Strands Agents SDK with a Bedrock foundation model
- **Runtime:** Amazon Bedrock AgentCore Runtime
- **Knowledge:** Bedrock Knowledge Bases (managed RAG)
- **Actions:** booking tools backed by Amazon DynamoDB

## What I explored

- Bedrock inference APIs
- Managed RAG (Bedrock Knowledge Bases) vs. a custom RAG pipeline, and when each fits

## Status

Workshop code, my changes and screenshots are being added. Until then, this README
describes what was built.
