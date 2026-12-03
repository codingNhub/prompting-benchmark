Prompting Technique Benchmark

Author: Muzammal Fatima

A controlled comparison of 8 prompting techniques on 5 English NLP tasks, using one open-weight model (openai/gpt-oss-20b via Groq), 100 examples per task.

No technique reliably wins. The best technique changes from task to task, and reformulation is best on three tasks but worst on two.
Fancier is not better here. Zero-shot CoT and 3-call self-consistency never ranked first.
Most gaps are noise. Only 7 of 33 comparisons against each task's best technique are distinguishable at 95% (paired bootstrap). Read the rankings as indicative, not definitive.
Best technique per task
Task (dataset)	Metric	Best technique	Score	Lowest
Sentiment (TweetEval)	Macro-F1	Few-shot CoT	0.7159	Reformulation, 0.6047
NER (MultiNERD)	Entity F1	Reformulation	0.7692	Few-shot CoT, 0.6957
Summarisation (XSum)	ROUGE-L	Few-shot CoT	0.1801	Reformulation, 0.1709
Question answering (TriviaQA)	Exact match	Reformulation	0.59	Zero-shot, 0.51
Paraphrase (GLUE MRPC)	Macro-F1	Reformulation	0.7472	CoT, 0.6464

The leader is never statistically separable from the runner-up on any task. Full tables with confidence intervals: results_summary.md.

Technique x task heatmap

Colour shows rank within each task column (metrics differ per task); self-consistency is not run on QA or summarisation.

Techniques

Zero-shot, few-shot (3 demonstrations), chain-of-thought, role, reformulation, self-consistency (3 samples, majority vote), structured output, few-shot CoT. This gives 38 of the 40 nominal combinations, because self-consistency is undefined for free-text QA and summarisation.

How to run
bash
git clone https://github.com/codingNhub/prompting-benchmark
cd prompting-benchmark
pip install -r requirements.txt

# 1. Add your Groq API key (configs/config.yaml is gitignored, never commit it)
cp configs/config_template.yaml configs/config.yaml

# 2. Run an experiment            <- confirm this command matches your entry point
python -m src.experiment_runner

# 3. Bootstrap confidence intervals -> outputs/tables/bootstrap_ci.csv
python -m src.bootstrap

Results are written to outputs/results/results_master.csv, raw predictions to outputs/predictions/. Runs resume from the last saved example. Free-tier Groq limits apply (30 requests/min, 200,000 tokens/day).

Reproducibility

Temperature 0.0 (self-consistency 0.7), seed 42 (self-consistency seeds 42, 43, 44), 100 examples per task. Parse failures are scored as wrong, not dropped. Methodology: methodology.md. Baselines and datasets: baselines.md.

Limitations

One model, one seed, English only (an Urdu extension is future work). Failed examples were re-queried unevenly across techniques, and QA and summarisation used a low reasoning-effort setting introduced part-way through. Summarisation metrics do not detect wrong facts. Token cost was not measured. Details are in the paper and baselines.md
