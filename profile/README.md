# K8s example porject
This repositories contain a simple, hands-on Kubernetes example project designed as a demo for introducing Kubernetes (K8s) basics to students.

## Purpose
The project demonstrates core K8s concepts like Pods, Deployments, Services, and Ingress through straightforward YAML manifests and a minimal application stack. It's perfect for beginners to see container orchestration in action — deploying, scaling, and exposing services without complex setups.

## Structure

App is an online notes manager, that consists of back-end written with Spring Boot, Java and front-end written with Vue 3 and Typescript. Everything is devided in 3 repos:
- [Devops](https://github.com/k8s-example-project/devops): contains everything connected with infrastructure: docker compose, Kubernetes manifests, et;
- [notes-api](https://github.com/k8s-example-project/notes-api): back-end part of app written with Spring Boot and Java;
- [notes-ui](https://github.com/k8s-example-project/notes-ui): front-end part of app written with Vue 3 and Typescript.
