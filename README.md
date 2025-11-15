# Kubernetes-Documentation

## Table of contents
- [Introduction](#INTRODUCTION)
- [Dependencies](#DEPENDENCIES)
- [Setting up requirements]
- [Installation (minikube, Kubernetes )]
 

## INTRODUCTION
This repo is about setting up, guide to kubernetes, setting up dependencies for kubernetes in local system and understanding core components. Primarily it focuses on practical aspects of kubernetes usage, covering the commands, concepts, configurations.

### Core Kubernetes Concepts
Kubernetes is a container orchestration system that automates deploying, scaling, and managing containerized applications across a cluster. It ensures applications run reliably by maintaining desired state, handling failures automatically, and distributing workloads efficiently.

 #### Cluster Architecture
- **Control Plane** —> Components that make global decisions for the cluster.
- **Worker Nodes** —> Machines that run application workloads.
- **etcd** —> Key-value store holding the entire cluster state.
- **API Server** —> Entry point for all Kubernetes operations.
- **Scheduler** —> Assigns Pods to nodes based on resources.
- **Controller Manager** —> Maintains desired state through control loops.

#### Workload Primitives
- **Pod** —> Smallest deployable unit; runs one or more containers.
- **ReplicaSet** —> Ensures a fixed number of identical Pods.
- **Deployment** —> Manages ReplicaSets and supports updates/rollbacks.
- **DaemonSet** —> Runs one Pod per node for system-level workloads.
- **StatefulSet** —> Manages stateful apps with persistent identities.
- **Job** —> Runs tasks until completion.
- **CronJob** —> Runs Jobs on a scheduled basis.

## DEPENDENCIES 
