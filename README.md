# Discord Auto-Post Controller (UI-DscPY)

A comprehensive Python-based desktop application for managing Discord auto-posting selfbots. This application provides a modern, dark-themed GUI (built with CustomTkinter) to manage multiple Discord accounts, set up automated message sending to specific channels at custom intervals, and monitor bot statistics.

## 🚀 Features

*   **Account Management:** Add, test, and remove multiple Discord selfbot tokens and backup accounts.
*   **Channel Configurations:** Configure multiple target channels with custom messages, posting intervals, and individual toggles.
*   **Bot Controls:** Start, stop, and restart auto-posting dynamically.
*   **Statistics:** View total messages sent, start times, and other bot statistics.
*   **Export/Import:** Export and import settings across sessions.
*   **Modern UI:** Dark-themed interface for comfortable usage.

## 📁 Project Structure and File Details

The project is organized into modular components separating the User Interface (`ui/`), Core Logic (`core/`), and utility helpers (`utils/`).

### Root Directory
*   **`Interface.py`**: The main entry point of the application. It initializes paths, sets up logging, configures the CustomTkinter UI theme, and launches the application.
*   **`requirements.txt`**: Lists all the necessary pip packages to run the application (e.g., `discord.py`, `customtkinter`, `aiohttp`, etc.).

### `/core` (Core Logic)
Handles backend operations, data management, and Discord communication.
*   **`__init__.py`**: Marks the directory as a Python package.
*   **`channel_manager.py`**: Manages the logic for channel configurations. It loads and saves channel settings (messages, intervals) and runs the async loops that actually send messages to Discord.
*   **`logging_setup.py`**: Configures the Python `logging` module to output logs to both the console and log files inside the `Error/` directory.
*   **`message_sender.py`**: Contains the API logic to validate Discord tokens and dispatch messages to Discord's HTTP API.
*   **`token_manager.py`**: Handles saving and loading Discord selfbot and backup tokens securely to local configuration files.

### `/ui` (User Interface)
Contains all CustomTkinter UI components, panels, and windows.
*   **`__init__.py`**: Exposes the main UI components for easy importing.
*   **`main_window.py`**: The primary application window. It sets up the tabbed interface, the log console, and coordinates between the different panels.
*   **`accounts_panel.py`**: The UI tab for adding, removing, and testing main Discord selfbot tokens.
*   **`backup_panel.py`**: The UI tab for managing backup accounts.
*   **`bot_controls.py`**: The UI panel responsible for starting, stopping, and restarting the selected bot account.
*   **`channels_panel.py`**: The UI tab where users can add target Discord channels, define the message to be sent, and specify the auto-posting interval.
*   **`statistics_window.py`**: A separate window/panel that displays session statistics like total messages sent and bot uptime.
*   **`exporter_panel.py`**: The UI tab allowing users to export or import their application data (accounts, channel configurations) for backups.

### `/utils` (Utility Helpers)
Helper modules used across the application.
*   **`__init__.py`**: Marks the directory as a Python package.
*   **`icon_manager.py`**: Loads and manages image assets/icons for the UI buttons and window icons.
*   **`path_helper.py`**: Ensures that required local directories (like `.Conf`, `Data`, `Error`) exist when the application starts.
*   **`time_parser.py`**: A utility for parsing human-readable time strings (like "5m", "1h") into seconds for the auto-posting intervals.
*   **`validators.py`**: Contains utility functions to validate inputs (e.g., ensuring a channel ID is numeric).

### Data Directories (Created automatically)
*   **`.Conf/`**: Stores account tokens and application settings.
*   **`Data/`**: Stores channel configurations and bot statistics.
*   **`Error/`**: Stores application log files.
*   **`assets/`**: Contains the image assets and icons used by the `IconManager`.

## 🛠️ Installation Guide

Follow these steps to set up and run the Discord Auto-Post Controller on your local machine.

### Prerequisites
*   **Python 3.12.1 (Recommended)**: Make sure Python is installed. You can download it from [python.org](https://www.python.org/downloads/).

### Step 1: Clone or Download the Repository
If you have Git installed, open your command prompt/terminal and run:
```bash
git clone <your-repository-url>
cd UI-DscPY
```
Alternatively, download the project as a ZIP file and extract it to a folder.

### Step 2: Install Dependencies
Run the following command to install the required pip packages:
```bash
pip install -r requirements.txt
```

### Step 3: Run the Application
Once the dependencies are installed, you can start the application by running the main interface script:
```bash
python Interface.py
```

### Step 4: First Time Setup
1. When the application launches, navigate to the **Accounts** tab to add your Discord token.
2. Go to the **Channels** tab to configure where you want to auto-post and set your messages and intervals.
3. Head to the **Bot Controls** tab, select your account, and hit **Start**.

---
> [!WARNING]
> **Selfbotting Disclaimer**: Automating user accounts (selfbotting) is against Discord's Terms of Service. Use this application responsibly and at your own risk. The developers are not responsible for any account bans.
