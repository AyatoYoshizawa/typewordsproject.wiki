# テーブル

```mermaid
erDiagram

user ||--o{word: ""
user ||--o{group: ""
user ||--o{lesson: ""
word ||--o{lesson: ""
group ||--o{word: ""

user {
  int id PK
  str name
}

word {
  int id PK
  str english UK
  str japanese
  int group_id FK
  int user_id FK
}

group {
  int id PK
  str name UK
  int user_id FK
}

lesson {
  int id PK
  int num
  int word_id FK
  str answer
  bool result
  int user_id FK
}
```
