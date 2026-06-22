# Heka Webhook Fixture

This repository serves as an integration testing environment for the **Hiero Contributor Identity Verification Platform (Heka)**. 

It is intentionally kept minimal and is used strictly to generate realistic GitHub webhook payloads (such as `pull_request.opened` and `pull_request.synchronize`) against a standardized repository structure. 

## Purpose
* To test the delivery of GitHub App webhooks to local Nginx/development tunnels.
* To validate the parsing of repository-level identity policies located in `.heka/config.yml`.
* To provide a sandbox for End-to-End (E2E) testing of Verifiable Presentation (VP) workflows via the Heka Web Wallet.

*Note: Do not submit actual code contributions to this repository.*