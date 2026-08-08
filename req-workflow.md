Workflow:

             T-1 TRADE FLOOR FEED
                     │
       ┌─────────────┼─────────────┐
       │             │             │
    Metadata        Audio       Transcript
       │             │             │
       └─────────────┼─────────────┘
                     ↓
              INGESTION LAYER
                     ↓
             VALIDATION / DQ
                     ↓
              CONVERSATION ID
                   JOIN
                     ↓
             MANIFEST GENERATOR
                     ↓
              MANIFEST STORE
                     ↓
              POLICY ENGINE
                     ↓
       ┌─────────────┼──────────────┐
       │             │              │
    Lexicon       NLP/ML       Context Rules
    Matching      Detection
       │             │              │
       └─────────────┼──────────────┘
                     ↓
              RISK SCORING
                     ↓
             SUSPICIOUS FLAG
                     ↓
        ┌────────────┼────────────┐
        ↓            ↓            ↓
     Alert       Dashboard     Case Mgmt
        │
        ↓
    INVESTIGATOR
        │
        ↓
    FEEDBACK LOOP

#Why this matters?
Suppose six months later Compliance asks:
"Why was conversation CONV-123456 flagged?"
You should be able to retrieve:

Conversation
     ↓
Manifest
     ↓
Metadata
     ↓
Transcript
     ↓
Exact matched phrase
     ↓
Lexicon version
     ↓
Policy version
     ↓
Risk score
     ↓
Timestamp in audio

MS: https://learn.microsoft.com/hu-hu/purview/communication-compliance-policies?utm_source=chatgpt.com
https://learn.microsoft.com/hu-hu/purview/trainable-classifiers-definitions#stock-manipulation

#Store raw data separately from derived data:

                DATA LAKE
                   │
       ┌───────────┼───────────┐
       ▼           ▼           ▼
      RAW        CURATED     RESULTS
       │           │           │
     audio      manifests    alerts
     metadata   transcripts  scores
     transcript             policy results

#Security Architecture:

Encryption at rest
Encryption in transit
RBAC
Secrets management
Audit logs
Data retention
Data masking
PII protection
Immutable raw storage
Access monitoring
