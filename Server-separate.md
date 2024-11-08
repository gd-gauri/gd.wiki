```mermaid
graph TB
    subgraph Gyandhan Account
        A[Gyandhan] 
        B[(Database 1)]
        C[Load Balancer 1]
        D[Auto Scaling Group 1]
        K[Security Group 1]
    end

    subgraph NBFC Account
        E[NBFC]
        F[(Database 2)]
        G[Load Balancer 2]
        H[Auto Scaling Group 2]
        L[Security Group 2]
    end

    %% Data Replication Flow
    B -- Database Replication --> F

    %% Data Flow
    A -- Data Flow --> B

     %% Data Flow
    E -- Data Flow --> F
    
    %% Application Sync
    A -- NBFC Flow --> E

    %% Data Sync Flow
    B <-- Database Sync --> F
    
    %% Load Balancer Config Sync
    C -- Config Replication --> G
    
    %% Auto Scaling Config Sync
    D -- Config Replication --> H

    %% Security Group Config Sync
    K -- Config Replication --> L
    
    %% Cloudflare Configuration
    I[Cloudflare DNS] --> C
    I --> G
    
    %% CloudWatch Monitoring
    J[CloudWatch] --> A
    J --> E
```

## Phase 2 -> API based approach. 
- NBFC account will have only NBFC data
- Gyandhan will send data to NBFC through API
    
```mermaid
graph TB
  subgraph Gyandhan Account
      A1[Gyandhan] 
      B1[(Database 1)]
      C1[Load Balancer 1]
      D1[Auto Scaling Group 1]
      K1[Security Group 1]
  end

  subgraph NBFC Account
      E1[NBFC Backend]
      F1[(Database 2)]
      G1[Load Balancer 2]
      H1[Auto Scaling Group 2]
      L1[Security Group 2]
  end

  %% Data Flow
    A1 -- Data Flow --> B1

  %% Application Sync
    C1 -- Gyandhan App --> A1
    A1 -- NBFC Flow --> G1
    G1 -- NBFC Backend --> E1

  %% Data Flow
    E1 -- Data Flow --> F1

  %% Cloudflare Configuration
    I1[Cloudflare DNS] --> C1
```

## User Mapping table

```mermaid
erDiagram
    CUSTOMER {
        string customer_id PK
        string gyandhan_user_id FK "User ID from Gyandhan DB"
        string nbfc_user_id FK "User ID from NBFC DB"
        string first_name
        string last_name
        string email
        string phone
        string address
        date date_of_birth
        string kyc_status
        timestamp created_at
        timestamp updated_at
        string created_by
        string updated_by
        boolean is_active
    }
```