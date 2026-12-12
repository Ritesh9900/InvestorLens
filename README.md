# AI-Powered Investor Intelligence Platform (InvestorLens)

## About

**InvestorLens** is an enterprise-grade financial RAG (Retrieval-Augmented Generation) and KPI intelligence platform built with **FastAPI**, **Azure OpenAI (GPT-4o & text-embedding-ada-002)**, **Azure AI Search**, and **Azure PostgreSQL**. It ingests corporate annual reports (PDFs), extracts structured financial KPIs and qualitative insights (risk factors, growth drivers), enables hybrid vector + keyword semantic search with an AI Analyst chat interface, and deploys to **Azure Kubernetes Service (AKS)** via **Docker** and **GitHub Actions**.

<img width="1906" height="945" alt="RAGproject" src="https://github.com/user-attachments/assets/5024af81-e07e-47ed-a4ab-a40c439522f2" />

## Frontend Dashboard

![InvestorLens Frontend Dashboard](assets/frontend-dashboard.png)

## System Architecture

The end-to-end architecture is modeled and compiled using [Archify](https://github.com/tt-a1i/archify):
* **Interactive Architecture Diagram**: [.archify/investorlens-architecture.html](.archify/investorlens-architecture.html)
* **Architecture Model Source**: [.archify/investorlens.architecture.json](.archify/investorlens.architecture.json)

Key Subsystems:
* **Edge & Ingress**: Azure Load Balancer routing public HTTP traffic to the InvestorLens FastAPI pod inside Azure Kubernetes Service (AKS).
* **Hybrid RAG Engine**: Semantic document ingestion, hybrid vector + keyword search via Azure AI Search, and LLM inference/KPI extraction with Azure OpenAI (GPT-4o & text-embedding-ada-002).
* **State & Persistence**: Financial KPI records and metric aggregations stored in Azure Database for PostgreSQL flexible server.
* **CI/CD Automation**: GitHub Actions workflow automatically building Docker containers, pushing to Azure Container Registry (ACR), and rolling out deployments to AKS.
