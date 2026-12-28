# The table of approved answers

The table is called `knowledge_chunks` and has 25 rows. 24 are questions and answers that I collected from public parking information, and one is a rule about human review. The rows are not published here, because the texts come from other websites.

| Column | Use |
|---|---|
| `id` | Row number |
| `Question` | The question that the answer belongs to |
| `Answer` | The approved text. The reply may only use this |
| `Category` | Topic |
| `Source` | Where the answer comes from |
| `English_keywords_danish_keywords` | Search words in both languages. The workflow searches here |
| `Requires_human_review` | If true, the reply must say that staff will review the case |
| `Confidence_level` | Given to the AI together with the answer |
| `embedding` | Empty. Left from an early idea about vector search, and not used |

The table holds no customer data.
