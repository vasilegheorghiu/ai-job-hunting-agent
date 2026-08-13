# Matching Algorithm

## Scoring Factors (0-100 Total)

### 1. Title Relevance (30 points)
- Exact title match (e.g., "Digital Analytics Manager" → "Digital Analytics Manager"): 30
- Close variant (e.g., "Digital Analytics Manager" → "Digital Performance Manager"): 20-25
- Related role (e.g., "Digital Analytics Manager" → "Performance Marketing Manager"): 10-15
- Unrelated role: 0

### 2. Skills Overlap (30 points)
- Each matched skill from the professional profile: +3-5 points
- Key skills weighted higher: GA4 (5), Digital Analytics (5), Performance Marketing (4), SEO (3), AI/ML (4)
- Maximum: 30 points

### 3. Location Match (15 points)
- Zurich (exact): 15
- Swiss German (Zug, Winterthur, Basel): 12
- Geneva/Lausanne (relocation open): 10
- Remote/Hybrid: 12
- Other Switzerland: 8
- Outside Switzerland: 0

### 4. Seniority Alignment (15 points)
- Mid/Senior (5+ years): 15
- Senior only: 12
- Mid-level: 10
- Head/Director: 5 (stretch)
- Junior/Entry: 0

### 5. Permit Friendliness (10 points)
- No permit restrictions mentioned: 10
- EU citizens welcome: 8
- Sponsorship available: 5
- Swiss nationals only: 0
- Unknown: 5

## Profile Baseline

```
Current Role: Digital Analytics Manager
Key Skills: GA4 (certified), Digital Analytics, Performance Marketing, SEO, 
           AI Strategy, Marketing Strategy, BigQuery, Data Visualization
Experience: 15+ years
Location: Zurich, Switzerland
Permit: B (EU/Romania) — allows employment in Switzerland
Languages: Romanian (native), English (fluent), German (A2-B1)
```

## Special Rules

- Jobs requiring fluent German receive a penalty (-10) unless the role is English-primary
- Jobs posted more than 30 days ago are flagged as potentially closed
- Jobs with 100+ applicants receive an urgency flag
- Jobs with explicit "Swiss nationals only" language are excluded entirely
