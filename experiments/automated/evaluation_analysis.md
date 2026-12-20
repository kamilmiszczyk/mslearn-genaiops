# Cloud Evaluation Analysis: Trail Guide Agent

## Evaluation Summary

Evaluated: 89 test cases  
Time: ~79 minutes (4735 s; three evaluations ran concurrently on a low-capacity deployment)  
Scoring: gpt-5-mini as an LLM judge (1-5 scale, threshold 3)

| Evaluator | Average Score | Pass Rate | Assessment |
|-----------|---------------|-----------|------------|
| Intent Resolution | 4.94 (n=49) | 100.0% | Excellent intent understanding |
| Relevance | 4.94 (n=52) | 100.0% | Excellent query-response alignment |
| Groundedness | 4.75 (n=61) | 95.1% | Good factual accuracy |
| **Average** | **4.88** | **98.4%** | **High Quality Overall** |

## Key Findings

### Strengths

- Very high average scores across all quality dimensions (>4.7)
- No intent resolution or relevance failures among scored items (100% pass rate)
- Pass rates above 95% demonstrate consistent quality

### Areas for Improvement

- Groundedness is the lowest metric (4.75) and the only one with failures (~3 of 61 scored items)
- Portal reports the run as Partial: only 49/78 (intent), 52/81 (relevance) and 58/80 (groundedness) items passed, because many items were not scored (likely judge rate limits on a low-capacity deployment); among scored items quality is very high
- Unscored items show "Error" in the portal and are spread randomly across queries and evaluators (e.g., items 33-39), indicating judge-side throttling rather than response quality issues

### Failed Evaluations Analysis

- **Common failure patterns**: Groundedness failures - responses include specific details (numbers, gear specifics, conditions) not present in the ground truth
- **Query types affected**: Detailed safety and gear-specific questions where the agent elaborates beyond reference material
- **Recommended improvements**: Instruct the agent to stay within verified information and avoid inventing specifics; increase judge model capacity so all items get scored

### CI/CD Observation

- The GitHub Actions workflow authenticated successfully via OIDC and started the cloud evaluation
- Runs longer than ~1 hour fail with AADSTS700024 because the GitHub OIDC assertion expires while the script polls
- Recommendation: increase judge model capacity, use a smaller dataset in CI, or split the pipeline into "start evaluation" and "collect results" jobs

## Automated Evaluation Benefits

- **Scales** to hundreds/thousands of items efficiently
- **Consistent** scoring criteria across all evaluations
- **Repeatable** and trackable over time
- **CI/CD ready** for integration into deployment pipelines
- **Detailed reasoning** provided for each score

## Recommended Use Cases

| Scenario | Recommended Approach | Rationale |
|----------|---------------------|-----------|
| Testing new prompts (50+ queries) | **Automated** | Scale, speed, consistency |
| Continuous integration testing | **Automated** | Fast feedback in pipelines |
| Baseline establishment | **Automated** | Quantifiable metrics at scale |
| Production monitoring (ongoing) | **Automated** | Continuous quality tracking |
| Investigating edge cases | **Manual review** | Deep dive into specific failures |

## Next Steps

1. Use automated evaluation as primary quality gate for agent changes
2. Increase judge model capacity so all items are scored and CI runs finish within the OIDC token lifetime
3. Establish alerting thresholds (e.g., groundedness < 4.5 fails deployment)
4. Schedule regular evaluations to track quality over time
5. Investigate unscored items and the groundedness failures