# DatasetImporter – System Report

**Version:** v1.0  
**Author(s):** Samer Sakor  
**Date:** 5/21/2025
---

## 1. Technical Overview

### ● Purpose

The **DatasetImporter** plugin is developed to simplify and automate the bulk import of dataset metadata into a **CKAN** instance. Its main objective is to allow CKAN administrators to upload a **ZIP folder** containing multiple **JSON metadata files**, each representing a dataset. The plugin then processes and inserts the datasets directly into the CKAN database and **reindexes** them to be immediately discoverable on the portal.

This tool helps:

- Reduce manual dataset entry  
- Ensure consistent metadata formatting  
- Speed up the onboarding of external repositories  
- Enforce controlled access, allowing only authorized administrators to perform imports

### ● Architecture

The plugin follows a **modular architecture** built around **CKAN’s extensibility system**. Below is an overview of the main components:

![Architecture Diagram](path/to/your/architecture-image.png)  
<!-- Replace the path above with the actual image path once uploaded -->

#### Key Components:

- **HTML Form (`form.html`)**: Collects user input (ZIP, organization, prefix, repository name).
- **JavaScript Logic (`form_logic.js`)**: Manages frontend interaction and task tracking.
- **`views.py`**: Flask endpoints to handle uploads, processing, and status tracking.
- **`insert.py`**: Core logic to parse JSON files, generate CKAN-compliant metadata, and insert datasets into the database.
- **CKAN CLI Call**: Triggers a reindex after import.

The plugin runs dataset processing in a **background thread** and uses a **simple in-memory status-tracking dictionary** to allow users to check the progress via a generated status link.
