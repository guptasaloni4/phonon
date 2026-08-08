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




MS: https://learn.microsoft.com/hu-hu/purview/communication-compliance-policies?utm_source=chatgpt.com
https://learn.microsoft.com/hu-hu/purview/trainable-classifiers-definitions#stock-manipulation

