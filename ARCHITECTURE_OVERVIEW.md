# HexStrike AI v6.0 - Architecture & Implementation Deep Dive

This document provides a comprehensive overview of the HexStrike AI platform, detailing its architecture, components, and implementation specifics.

---

## 1. System Architecture

HexStrike AI uses a distributed, two-tier architecture designed for extensibility and autonomous operation.

### 1.1 Components
*   **Backend Security Server (`hexstrike_server.py`)**: A Flask-based REST API server that handles all heavy lifting, including tool orchestration, AI logic, and process management.
*   **MCP Client (`hexstrike_mcp.py`)**: Built on the FastMCP framework, it acts as a bridge between LLM agents (like Claude) and the backend server.
*   **External Toolset**: 150+ integrated security tools (Nmap, Gobuster, SQLMap, etc.) managed by the backend.

### 1.2 Communication Protocol
The MCP Client communicates with the Backend Server via HTTP/REST.
*   **Tool Registration**: The MCP client registers Python functions as "tools" available to the LLM.
*   **Execution**: When an LLM calls a tool, the client sends a POST request to the corresponding endpoint on the backend (e.g., `/api/tools/nmap`).
*   **Response**: The backend returns JSON data containing stdout, stderr, and metadata (execution time, success status).

---

## 2. Intelligent Decision Engine (IDE)

Located in `hexstrike_server.py`, the `IntelligentDecisionEngine` class is responsible for autonomous tool selection and optimization.

### 2.1 Implementation Details
*   **Target Profiling**: The `analyze_target(target)` method uses regex and socket lookups to determine the `TargetType` (WEB_APPLICATION, NETWORK_HOST, API_ENDPOINT, CLOUD_SERVICE, BINARY_FILE).
*   **Tool Effectiveness Map**: A hardcoded dictionary `tool_effectiveness` assigns scores (0.0 to 1.0) to tools based on their relevance to specific target types. For example, `sqlmap` has a 0.9 score for `WEB_APPLICATION`.
*   **Attack Chaining**:
    *   `AttackStep`: Encapsulates a tool, its parameters, and expected outcome.
    *   `AttackChain`: A sequence of `AttackStep` objects.
    *   Logic: The engine selects an `attack_pattern` (e.g., `web_reconnaissance`) and instantiates a chain tailored to the target profile.
*   **Parameter Optimization**: The `optimize_parameters` method (and the `ParameterOptimizer` class) dynamically modifies command-line flags. It can:
    *   Add `-T2` for stealth.
    *   Add technology-specific extensions (e.g., `.php` if PHP is detected).
    *   Enable NSE scripts in Nmap if vulnerabilities are the focus.

---

## 3. Intelligent Error Handling & Recovery

The platform is designed to handle failures gracefully during autonomous runs.

### 3.1 `IntelligentErrorHandler`
*   **Error Classification**: Uses `classify_error(message)` with regex to map stderr output to `ErrorType` (TIMEOUT, RATE_LIMITED, PERMISSION_DENIED, etc.).
*   **Recovery Strategies**:
    *   `RETRY_WITH_BACKOFF`: Retries the command with increasing delays.
    *   `SWITCH_TO_ALTERNATIVE_TOOL`: For example, if `gobuster` fails, it might switch to `feroxbuster`.
    *   `ADJUST_PARAMETERS`: Reduces thread counts or increases timeouts.

### 3.2 `GracefulDegradation`
If a primary tool fails completely, the system attempts to fill the gap using basic Python-based checks (e.g., manual socket checks if Nmap fails).

---

## 4. Specialized Workflow Managers

These classes encapsulate domain-specific security knowledge:

*   **`BugBountyWorkflowManager`**: Implements 4 phases: Subdomain Discovery, HTTP Service Discovery, Content Discovery, and Parameter Discovery. It uses a `priority_score` to focus on high-impact vulnerabilities.
*   **`CTFWorkflowManager`**: Suggests tools and strategies based on challenge categories (Crypto, Pwn, Web, etc.).
*   **`FileUploadTestingFramework`**: Contains a list of `malicious_extensions` and `bypass_techniques` (double extensions, null bytes) to automate upload exploitation.

---

## 5. AI Exploit Generation & Vuln Intel

### 5.1 `AIExploitGenerator`
Uses a template system to generate functional Python scripts for:
*   **Buffer Overflows**: x86/x64 templates with ROP chain support.
*   **Web RCE**: Exploits using the `requests` library.
*   **Deserialization**: Templates for Python Pickle and other formats.

### 5.2 `CVEIntelligenceManager`
*   Fetches real-time data from vulnerability feeds.
*   Analyzes "exploitability" based on the presence of public PoCs and vulnerability characteristics.

---

## 6. Infrastructure & Performance

### 6.1 Process Management
*   **`ProcessPool`**: A thread-safe pool that manages worker threads for concurrent tool execution.
*   **`EnhancedProcessManager`**: Handles asynchronous tasks, tracking their PID, status, and progress. It supports pausing and resuming processes.

### 6.2 Caching & Telemetry
*   **`AdvancedCache`**: An LRU (Least Recently Used) cache for storing command results. It uses a hash of the command string as the key.
*   **`TelemetryCollector`**: Tracks system metrics (CPU, Memory) and execution statistics (total commands, success rate).

---

## 7. Web Testing Components (The "Burp" Suite)

### 7.1 `HTTPTestingFramework`
*   **Spidering**: Recursive URL discovery.
*   **Intruder/Repeater**: Manual and automated request manipulation.
*   **Match & Replace**: Regex-based traffic rewriting.

### 7.2 `BrowserAgent`
A Selenium wrapper that provides:
*   Headless navigation and screenshotting.
*   Deep DOM analysis (identifying forms, scripts, and sensitive fields).
*   Active tests for reflected XSS by injecting payloads into a live browser context.

---

## 8. Modern Visual Engine

The `ModernVisualEngine` class provides consistent UI across the platform:
*   **Theming**: A "Blood-Red" hacker theme using ANSI escape codes.
*   **Formatting**: Stylized headers, vulnerability cards, and real-time progress bars.
*   **Dashboard**: A live view of all system activity and metrics.

---

## 9. Key Files Summary

| File | Role |
| :--- | :--- |
| `hexstrike_server.py` | Main backend server; contains 90% of the logic. |
| `hexstrike_mcp.py` | FastMCP implementation; defines tool interfaces for AI. |
| `requirements.txt` | Dependencies including Flask, Selenium, BeautifulSoup, and Requests. |
| `hexstrike-ai-mcp.json` | Configuration for MCP client integration. |
