# Module-Validator

A comprehensive pipeline for managing, checking, scoring, and synchronizing the state of custom software modules and services.

## Description

Module-Validator provides an end-to-end system for the lifecycle management of software modules and services. The repository houses a suite of automated scripts and configuration files designed to handle complex validation, setup, build, synchronization, and state management tasks.

The pipeline enables users to consistently manage their module states, ensuring that all generated code adheres to predefined standards and system integrity requirements.

## Features

*   **Configuration Management:** Manages module and service parameters through TOML configuration files (`module_config.toml`, `supabase_config.toml`).
*   **Setup Automation:** Provides scripts for module initialization, dependency setting, and environment setup.
*   **Module and Service Generation:** Facilitates the process of generating software modules and saving build artifacts.
*   **Checking and Validation:** Includes mechanisms for thorough module checks (`check_runner.sh`, `fwtpm_check.sh`) and self-testing to ensure module integrity.
*   **State Synchronization:** Scripts dedicated to synchronizing operational state and data (`sync_calling_cards.sh`).
*   **Scoring and Gatekeeping:** Implements scoring logic and gating mechanisms to control the progression of the module pipeline (`scoring_gate.sh`).
*   **Publishing and Webhook Testing:** Automates deployment processes (`publish_ppa.sh`) and validates external integration points (`webhook_test.sh`).
*   **Traffic Analysis & Fix Logic:** Includes tooling for performance review and defining prioritization flows (`traffic_analysis_runbook.bash`, `prior-fix-diff.sh`).

## Setup

### Prerequisites

This pipeline relies on a robust shell environment and standard Unix tooling (bash, sh, git). Ensure you have:

1.  **`make`:** Required for the build processes.
2.  **Shell environment:** Scripts rely on common Bash/Shell commands.

### Installation and Execution

The repository provides several automated pipeline scripts designed to be run sequentially or individually.

**1. Configuration:**
Ensure your `module_config.toml` and `supabase_config.toml` files are correctly configured according to your module's specific requirements before executing subsequent steps.

**2. Initial Setup:**
Use the following initial script to set up the execution environment and necessary resources:
```bash
./module_setup.sh
```

**3. Module Generation and Building:**
The core module creation and building process is handled by:
```bash
./generate_module.sh
./build_saver.sh
```

**4. Running the Full Pipeline:**
For full execution of validation, checking, scoring, and synchronization steps, the overall pipeline is typically initiated by the following workflow (script execution order implied, determined by configuration):
```bash
./check_runner.sh
./scoring_gate.sh
./sync_calling_cards.sh
# Followed by service, testing, and publishing steps:
./services.sh
./webhook_test.sh
```

## Contributing

Contributing new feature requests, reporting bugs, or suggesting improvements to the pipeline workflow is welcome. Please ensure that all proposed changes integrate seamlessly into the existing validation and synchronization framework.