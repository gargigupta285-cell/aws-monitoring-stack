# AWS Monitoring Stack

## Overview

A beginner DevOps project that deploys a monitoring stack on an AWS EC2 Ubuntu server using Docker Compose.

The stack consists of:

* Grafana (Visualization)
* Prometheus (Metrics Collection)
* Node Exporter (System Metrics)

## Architecture

EC2 Ubuntu Server
↓
Node Exporter
↓
Prometheus
↓
Grafana
↓
Dashboard

## Features

* CPU Monitoring
* Memory Monitoring
* Disk Usage Monitoring
* Network Monitoring
* Containerized Deployment using Docker Compose

## Technologies Used

* AWS EC2
* Ubuntu Linux
* Docker
* Docker Compose
* Prometheus
* Grafana
* Node Exporter

## What I Learned

* Docker container management
* Docker Compose for multi-container applications
* Container networking
* Prometheus metric scraping
* Grafana dashboards and data sources
* AWS Security Group configuration
* Linux server administration

## Future Improvements

* Configure Grafana alerts
* Add container monitoring
* Add persistent storage volumes
* Monitor multiple servers
