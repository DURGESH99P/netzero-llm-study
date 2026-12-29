# Can we trust an LLM to read company climate reports?

An LLM can read a long report in seconds, but a wrong answer looks as confident as a right one. This study tests how often an LLM extracts climate targets correctly, and whether the way we search the report changes the answer.

**Main finding:** the search step mattered more than the LLM. With the right pages, the LLM got all 10 values right. Without them, it left fields blank and did not give wrong values.

## Results

Two reports, five values each, checked against answers I read from the reports myself.

| Search question | Search method | Correct | Blank | Wrong |
|---|---|---|---|---|
| Report's own words | BM25 | **10** | 0 | 0 |
| Report's own words | Embeddings | 6 | 4 | 0 |
| Everyday words | BM25 | 1 | 9 | 0 |
| Everyday words | Embeddings | **5** | 5 | 0 |

- **BM25** (matches words) was best when the question used the report's vocabulary, but nearly failed when it did not.
- **Embeddings** (match meaning) were less accurate at first but steadier when the wording changed.
- **Quotes:** 10 of the 11 quotes the LLM gave matched the page exactly.

## How it works

```mermaid
flowchart LR
  A[PDF report] --> B[Text by page]
  B --> C[Search: BM25 or embeddings]
  C --> D[Top 5 pages]
  D --> E[LLM agent fills in the fields]
  E --> F[Check values and quotes]
```

The LLM, instructions and scoring stay the same in every test. Only the pages change.

## Files

| File | What it is |
|---|---|
| `netzero.ipynb` | The full study: code, results and conclusions |
| `answer_key.csv` | The correct values, read from the reports by hand |
| `requirements.txt` | Package versions |

You can read the notebook with its results here on GitHub without running anything.

## Run it yourself

You need Python 3.11, 3.12 or 3.13 and an [OpenRouter](https://openrouter.ai) API key.

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
mkdir -p reports results
```

1. Create a file named `.env` containing `OPENROUTER_API_KEY=your_key`.
2. Download the two reports into `reports/` with these names. They are copyrighted, so they are not included here.
   - `maersk_2023.pdf`: [Maersk Sustainability Report 2023](https://investor.maersk.com/static-files/9ecfc231-cc83-44a0-afca-6b209551822b)
   - `holcim_2023.pdf`: [Holcim Climate Report 2023](https://www.holcim.com/sites/holcim/files/2024-04/28022024-holcim-climate-report-2023.pdf)
3. Open `netzero.ipynb` and run all cells.

The model is `nvidia/nemotron-3.5-super-vl:free`, used on 28 December 2026. Free models can change or be withdrawn, so a new run may give different answers.

## Limits

- Two reports, one LLM and one small embedding model. These results show a pattern worth testing, not a general rule.
- The page count and rules were chosen on the same two reports.
- Every field had an answer, so I did not test reports with no target.

## Next steps

1. Combine BM25 and embeddings (hybrid search), since each is strong where the other is weak.
2. Test on new reports, including some with no net zero target.
3. Add a second agent that searches again when a field comes back blank.

## Author

Durgesh Patil
