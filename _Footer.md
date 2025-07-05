sequenceDiagram
    UBA-DS->>Kinesis: Raw alerts
    Kinesis->>Splunk: CEF Format
    Kinesis->>QRadar: LEEF Format
    Kinesis->>Elastic: JSON
    Kinesis->>S3: Archival (Parquet)