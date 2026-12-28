---
type: category-moc
category: infra
total_projects: 1
---

# infra

> 1 projects

```dataview
TABLE language, stars, confidence_grade
FROM "output/cards"
WHERE contains(categories, "infra")
SORT confidence_score DESC
```

## Projects

- [[Gamer92000--echo-dot-assist|Gamer92000/echo-dot-assist]] — Turn Amazon Echos (Echo Dot 3, Echo Dot 2, Echo 2) into local Home Assistant voice satellites. Keeps Amazon's mic processing and wake word engine, replaces Alexa with a small C daemon speaking ESPHome or Wyoming. Multiroom music via Music Assistant, Bluetooth speaker and proxy, no cloud.