# OrderFlow batch workflow exercise

OrderFlow is a single Java 17+ Maven project with two executable CLIs:

- `orderflow-workflow.jar` — Task 1: CSV workflow replay, state-machine audit, invalid-event log, XLSX report, and highlights.
- `orderflow-pipeline.jar` — Task 2: JSONL request parse/validate/enrich/export pipeline, timeline text export, XLSX summary, and rejection notes.

The production code uses only the Java standard library. The Maven build uses JUnit Jupiter for tests and the Maven Shade plugin to produce the two runnable jars.

## Project layout

```text
sample-data/
  workflow-definition.json
  order-events.csv
  requests.jsonl
  SHA256SUMS.txt
src/main/java/com/orderflow/common/      shared CLI, JSON, CSV, wrapping, XLSX writer
src/main/java/com/orderflow/workflow/    Task 1 workflow replay
src/main/java/com/orderflow/pipeline/    Task 2 request pipeline
src/test/java/com/orderflow/pipeline/    JUnit 5 tests
scripts/run-all.sh                       one-command build + run both tasks
scripts/build-local.sh                   javac fallback for minimal environments
out/                                     generated sample outputs
```

## Build

Primary build command:

```bash
mvn clean package
```

Expected jar outputs:

```text
target/orderflow-workflow.jar
target/orderflow-pipeline.jar
```

A minimal fallback script is included for environments that have Java but not Maven:

```bash
./scripts/build-local.sh
```

## One-command run from a clean checkout

```bash
./scripts/run-all.sh
```

The script uses `mvn clean package` when Maven is available. If Maven is missing, it falls back to `javac` so the CLIs can still be executed and verified.

## Run Task 1 directly

```bash
java -jar target/orderflow-workflow.jar \
  --events sample-data/order-events.csv \
  --definition sample-data/workflow-definition.json \
  --out-dir ./out
```

Generated files:

```text
out/workflow-audit.jsonl
out/invalid-events.log
out/workflow-report.xlsx
out/highlights.md
```

`workflow-report.xlsx` contains the required `Summary`, `InProgress`, `COMPLETED`, `FAILED`, and `CANCELLED` sheets. `out/highlights.md` contains the top five longest orders with three critical steps each and the top five anomalies.

## Run Task 2 directly

```bash
java -jar target/orderflow-pipeline.jar \
  --input sample-data/requests.jsonl \
  --out-dir ./out
```

Generated files:

```text
out/request-timeline.txt
out/parse-errors.log
out/pipeline-summary.xlsx
out/rejections.md
```

`request-timeline.txt` exports only accepted requests. Every block contains the request header, the fixed five-second display window, an English summary wrapped to 80 characters, and a Hindi summary generated from the local `ResourceBundle` glossary in `HindiMessages.java`.

## Tests

JUnit 5 tests are included for:

- malformed JSONL parse errors,
- validation failure for `CANCEL_ORDER` without `order_id=`,
- 80-character timeline wrapping,
- multi-line payload safety so a payload cannot split across timeline blocks.

Run them with:

```bash
mvn test
```

## Sample data

The included sample files satisfy the assignment minimums:

- `order-events.csv`: 119 event rows, covering `COMPLETED`, `FAILED`, `CANCELLED`, and in-progress orders.
- `requests.jsonl`: 60 lines, including accepted requests, validation rejections, escaped multi-line payload content, and malformed JSONL parse errors.

Checksums are in `sample-data/SHA256SUMS.txt`.

## Local verification summary

The generated `out/` folder was produced by running `./scripts/run-all.sh` in this environment. Because Maven and Gradle were not installed in the container, the script used `scripts/build-local.sh` with `javac` and then executed both jars. The exact command log is in `build-proof.txt`; the environment proof and honesty note are in `README.txt`.
