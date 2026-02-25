# Digdir Leaderboard

A Spring Boot application with a React frontend for tracking and displaying workout leaderboard data.

## Overview

This application displays leaderboard data for different exercises (bench press, deadlift) by reading records from text files. The data is served via REST API endpoints and consumed by a React frontend.


### Database schema
```mermaid
 erDiagram
      USER {
          bigint id
          string email
          boolean verified
          boolean active
          string username
          string password
          bigint role_id
      }

      ROLE {
          bigint id
          string name
      }

      EXERCISE {
          bigint id
          string name
          string description
          string metric_type
          string unit
          string sort_direction
      }

      RESULT {
          bigint id
          bigint user_id
          bigint exercise_id
          decimal value
          datetime performed_at
          string notes
      }

      BADGE {
          bigint id
          string name
          string description
          string icon_url
      }

      USER_BADGE {
          bigint id
          bigint user_id
          bigint badge_id
          datetime awarded_at
      }

      ROLE ||--o{ USER : has
      USER ||--o{ RESULT : records
      EXERCISE ||--o{ RESULT : measures
      USER ||--o{ USER_BADGE : earns
      BADGE ||--o{ USER_BADGE : awarded
```

### Adding a new record

Alice Johnson,110.0  
Bob Williams,135.5  
Charlie Brown,102.0  
New Person,115.5
