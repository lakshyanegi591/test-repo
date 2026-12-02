# GGDS-202 Webhook Service

A lightweight service for receiving, validating, and processing event notifications sent from external providers.

## Overview

Incoming requests are verified before any downstream work runs so malformed or unauthenticated payloads are rejected early. Valid events are normalized into an internal format and dispatched to the appropriate handler.

## Setup

1. Clone the repository and move into the project directory:
   ```bash
   git clone [https://github.com/lakshyanegi591/test-repo.git](https://github.com/lakshyanegi591/test-repo.git)
   cd test-repo
