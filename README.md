Clawd Mochi 🤖

An interactive desk companion developed as a collaborative team project using ESP32-C3, a TFT display and MQTT communication.

Features

- Remote expression control
- Animated display expressions
- MQTT-based communication
- Token usage and cost tracking
- Device-specific configuration

Technologies Used

- ESP32-C3
- Python
- MQTT
- TFT Display

Project Files

- "send_expression.py" – Sends remote expression commands.
- "send_usage.py" – Sends token usage and cost data.
- "requirements.txt" – Python dependencies.

Installation

Install the required dependency:

pip install -r requirements.txt

Usage

Send an expression:

python send_expression.py happy

Send usage data:

python send_usage.py --tokens 12345 --cost 0.50

Team

Developed collaboratively by a team of five members, with shared responsibilities across the project.

Credits

Based on the original Clawd Mochi project. Original creators and applicable licences are acknowledged.
