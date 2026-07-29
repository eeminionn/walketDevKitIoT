# Walter DevKit IoT instructions

- This is an ESP32-S3 and cellular/GNSS prototype. Do not change modem, cellular, GNSS, socket, or power-management behavior without a documented hardware test plan.
- Keep SIM details, SMS recipients, APN credentials, private endpoints, tokens, and device identifiers out of the repository. Use placeholders for examples and configure real values locally or through deployment secrets.
- Treat location and safety-event data as sensitive. Do not add coordinates, personal contact information, or raw telemetry to fixtures, logs, or documentation.
- Use bounded retries and failure-safe behavior; a failed network operation must not cause uncontrolled modem or battery usage.
