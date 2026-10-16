### DS3000 — Introduction to Machine Learning

# COURSE PROJECT – Fall 2026

- *one evolving Jupyter notebook • three in-lab demonstrations*
4 students (may change based on **Project weight** 45% of final course grade **Group size** enrolment number) within the same lab

|Project weight|45% of final course grade|Group size|enrolment number) within the same lab|
|---|---|---|---|
||||section|
|In-lab marking|Three stages: Labs 5, 8 and 11|Presentation|Live notebook and outputs demo|

# 1. Project objective

Build and evaluate a complete machine-learning pipeline on one approved public dataset. The project develops alongside the labs. Each group applies the week’s method to its own data, records the work in one evolving Jupyter notebook, and demonstrates evidence at three marked checkpoints. Each phase builds on the one before it, so the analysis accumulates rather than restarting.

The grade rewards correct implementation, appropriateness of methodology, fair model comparison, reproducibility, clear analysis, interpretation of results, and demonstrated understanding of the work—not the smallest raw error or the most complicated architecture. Live questions or small code modifications may be used to assess individual understanding.

### Submission contract

All executable and analytical project work must be in DS3000_Project_GroupNN.ipynb. The group also submits a GitHub repository and a four-page full report. The final Lab 11 demonstration is the complete project presentation through the executed notebook and its outputs.

## 1.1 Required core task

- Problem statement tied to a real dataset.
- Exploratory data analysis, preprocess and split the dataset appropriately, define the target before modelling.
- A comparison of all model families under the same split and metrics.
- Tune all models on validation data alone (select hyperparameters using validation data only; the test set remains untouched until the final stage).
- Final results on a test set held out since Phase 1.
- Watch carefully for data leakage.
- Explain when the final model succeeds, when it fails, and what evidence supports the conclusions.

<u>DS3000 Project 2026 Course Project</u>

# 2. How the project follows the labs

Reserve time after each tutorial/lab assignment to transfer that method to the project dataset. You have the chance to conveniently work with your group members during the lab hours and get help from the TAs for any issues/questions. The notebook should grow in the same order as the course.

|Lab|Activity|Required progress|
|---|---|---|
|Lab 1 (Sep 17)|Tutorial|Environment setup and SLR tutorial. Claim a dataset; run initial exploratory analysis; identify the target column and confirm whether the task is regression or classification.|
|Lab 2 (Sep 24)|Tutorial|MLR tutorial. Last chance to claim a dataset (if you haven’t done so in Lab 1). Clean the data, handle missing values, and create and freeze the train/validation/test split.|
|Lab 3 (Oct 1)|Tutorial and 1in-lab assignment|Maximum likelihood; fit baseline regression model on the training split and record test performance.|
|Lab 4 (Oct 8)|Tutorial|Fit and compare classifiers (LR, SVM, KNN); justify the evaluation metric for your dataset.|
|Lab 5 (Oct 22)|STAGE 1 DEMO|Present data preparation, EDA, the frozen data split, and baseline results; justify the metric choice and the handling of missing values.|
|Lab 6 (Oct 29)|Tutorial and 2in-lab assignment|Regularization, CV, model selection, and DT/XGB/RF. Apply regularization and cross-validation; add ensembles to your project.|
|Lab 7 (Nov 5)|Tutorial|Train an MLP on your dataset; inspect learning curves and check for overfitting.|
|Lab 8 (Nov 12)|STAGE 2 DEMO|Compare model families on frozen test set; tune them on validation data only; report the hyperparameter search and the computational cost of each model.|
|Lab 9 (Nov 19)|Tutorial and 3in-lab assignment|Clustering and CNN. Add unsupervised structure to your analysis (if applicable); groups with image datasets build their CNN here.|
|Lab 10 (Nov 26)|Tutorial|Dimensionality reduction tutorial. Apply PCA or another reduction method and report what it reveals about the feature space.|
|Lab 11 (Dec 3)|STAGE 3 FINAL DEMO|One evaluation on the frozen test set, reported once. Additional analysis (e.g., uncertainty /fairness discussion; optional), robustness/sensitivity evidence, deployment limitations, failure and limitations analysis. Present the complete project end-to-end through code and outputs. Hardware deployment (optional).|

## After the last lab (Lab 11): Polish notebook; write four-page report; submit final GitHub and report.

**Fall Reading week**: Oct 10-18 (no labs/classes)

## 2.1 Evidence discipline

- Before each demo, push the current notebook and record the GitHub commit hash. Marking is based on that checkpoint plus the incremental Git activities for individual group members, as well as live demo.
- Long training does not need to be repeated live. Keep outputs, checkpoints, logs and a lightweight smoke-test cell so the TA can verify the pipeline.
- Every group member must be able to explain the data, split, models, results and code decisions.

# 3. Groups & Datasets

## 3.1. Forming a group

A group is **four students** from the same lab section. The requirement to share a section exists because the presentation and the code demonstration are graded in that section's lab slot. All four members are expected to contribute equally to the analysis, the code, the report, and the presentation.

Register your group on **OWL Brightspace**, in the project group tool, by your Week 2 lab. OWL then issues a **group** **number**, which identifies your group for the rest of the term: the TA records it beside your dataset when you book, and it appears at the top of every phase submission alongside your dataset ID. A group that has not registered cannot book a dataset.

**Individual marks can differ within a group.** The instructor and TAs question members individually during the lab demonstrations. A member who cannot explain the group's code and choices does not receive the group's mark. Divide the work so that every member understands all of it, rather than so that each member owns a quarter of it.

## 3.2. Dataset selection

Choose one unclaimed dataset from the verified pool and register on OWL directly, or in the lab with TAs (Lab 1 or if you couldn’t do it, in Lab 2, which is your **last chance**). **Working outside the catalog.** A group that would prefer to use a dataset of its own may propose one, but the proposal must be **approved by the TA of your lab section before** **any work begins**. The deadline is the same (end of Lab2, Sep 24).

|Rule|Required implementation|
|---|---|
|Split|Data split (e.g., 60% train / 20% validation / 20% test).|
|Preprocessing|Fit scalers, imputers, encoders and feature-selection decisions on training data only (watch for leakage)|
|Metrics|Report multiple metrics (e.g., MSE, MAE, RMSE, Accuracy, F1-Score, Recall, Precision, etc. (any one applicable).|
|Fair comparison|Use identical settings (e.g., splits, augmentation, metrics and test instances) across models for fair comparison and record the number of parameters, training time and seed.|
|Hyperparameter Optimization (HPO)|Do the HPO for the selected models and report the configurations and results. They should be optimized on the validation set only.|

## Verified data pool

|#|Dataset|Access link|
|---|---|---|
|1|Miami House Sale Prices|[https://www.openml.org/d/43093|](https://www.openml.org/d/43093|)
|2|Concrete Compressive Strength|[https://www.openml.org/d/44959|](https://www.openml.org/d/44959|)
|3|Online Shopper Purchase Intent|[https://www.openml.org/d/45060|](https://www.openml.org/d/45060|)
|4|Home-Equity Loan Default|[https://www.openml.org/d/46483|](https://www.openml.org/d/46483|)
|5|Superconductor Critical Temperature|[https://www.openml.org/d/43174|](https://www.openml.org/d/43174|)
|6|Pumpkin Seed Variety|[https://www.openml.org/d/46951|](https://www.openml.org/d/46951|)
|7|Heart Failure Prediction|[https://www.kaggle.com/datasets/fedesoriano/heart-failure-prediction|](https://www.kaggle.com/datasets/fedesoriano/heart-failure-prediction|)
|8|Phishing Website Detection|[https://www.openml.org/d/46963|](https://www.openml.org/d/46963|)

|#|Dataset|Access link|
|---|---|---|
|9|Brain Tumor MRI (image)|[https://www.kaggle.com/datasets/deeppythonist/brain-tumor-mri-dataset|](https://www.kaggle.com/datasets/deeppythonist/brain-tumor-mri-dataset|)
|10|Student Performance Factors|[https://www.kaggle.com/datasets/lainguyn123/student-performance-factors|](https://www.kaggle.com/datasets/lainguyn123/student-performance-factors|)
|11|Used Fiat 500 Resale Price|[https://www.openml.org/d/46907|](https://www.openml.org/d/46907|)
|12|Avocado Retail Prices|[https://www.openml.org/d/43927|](https://www.openml.org/d/43927|)
|13|Bank Customer Churn|[https://www.kaggle.com/datasets/santoshd3/bank-customers|](https://www.kaggle.com/datasets/santoshd3/bank-customers|)
|14|Washington DC Bike-Share Demand|[https://www.openml.org/d/1414|](https://www.openml.org/d/1414|)
|15|Seoul Bike-Share Hourly Demand|[https://www.openml.org/d/46328|](https://www.openml.org/d/46328|)
|16|Plant Leaf Diseases (image)|[https://universe.roboflow.com/college-whx3b/plant-leaf-diseases|](https://universe.roboflow.com/college-whx3b/plant-leaf-diseases|)
|17|Football Player Position|[https://www.openml.org/d/46763|](https://www.openml.org/d/46763|)
|18|Video Transcoding Time|[https://www.openml.org/d/44974|](https://www.openml.org/d/44974|)
|19|Cardiovascular Disease Screening|[https://www.openml.org/d/45547|](https://www.openml.org/d/45547|)
|20|HELOC Credit-Line Risk|[https://www.openml.org/d/45023|](https://www.openml.org/d/45023|)
|21|University Dropout and Academic Success|[https://www.openml.org/d/46960|](https://www.openml.org/d/46960|)
|22|Credit-Card Default (Taiwan)|[https://www.openml.org/d/46919|](https://www.openml.org/d/46919|)
|23|SEN12FLOOD Flood Detection (image)|[https://www.kaggle.com/datasets/rhythmroy/sen12flood-flood-detection-dataset|](https://www.kaggle.com/datasets/rhythmroy/sen12flood-flood-detection-dataset|)
|24|Newspaper Subscription Churn|[https://www.openml.org/d/44226|](https://www.openml.org/d/44226|)
|25|Irish Wind Speed|[https://www.openml.org/d/503|](https://www.openml.org/d/503|)
|26|Injury Severity in Fatal Crashes|[https://www.openml.org/d/45066|](https://www.openml.org/d/45066|)
|27|Beijing PM2.5 Air Quality|[https://www.openml.org/d/46285|](https://www.openml.org/d/46285|)
|28|AI vs Human Content Detection (image)|[https://www.kaggle.com/datasets/pratyushpuri/ai-vs-human-content-detection-1000-record-in-](https://www.kaggle.com/datasets/pratyushpuri/ai-vs-human-content-detection-1000-record-in-) 2025|
|29|Data-Scientist Job Change|[https://www.openml.org/d/46935|](https://www.openml.org/d/46935|)
|30|Food Ingredients and Recipes (image)|[https://www.kaggle.com/datasets/pes12017000148/food-ingredients-and-recipe-dataset-with-](https://www.kaggle.com/datasets/pes12017000148/food-ingredients-and-recipe-dataset-with-) images|
|31|Body Temperature from Thermal Imaging|[https://www.openml.org/d/46613|](https://www.openml.org/d/46613|)
|32|Protein Structure Deviation|[https://www.openml.org/d/46588|](https://www.openml.org/d/46588|)
|33|Digital Camera Pricing|[https://www.openml.org/d/43714|](https://www.openml.org/d/43714|)
|34|Garment Production-Line Productivity|[https://www.openml.org/d/43250|](https://www.openml.org/d/43250|)

|||DS3000 Project 2026||Course Project|
|---|---|---|---|---|
|#|Dataset|Access link|||
|35|Speed-Dating Match Outcome A broken download must be reported immediately,|4. Stage 1 — Data understanding and baseline|[https://www.openml.org/d/40536](https://www.openml.org/d/40536) not replaced silently|.|
||Lab 5 • 5%|The notebook must be executed with outputs visible.|||
|• • • • • •|exploratory figures. based on your problem type). Stage 1 marking (5 points)|Split diagram/table; scaler and imputer. One concrete conclusion and one unresolved risk to investigate next.|Comparison table with metrics, parameters, training and test time and baseline improvement.|Dataset loading, cleaning, exact target, unit, gaps, duplicates, missingness and at least two informative At least two simple baseline models covered in the labs (e.g., SLR or MLR, Logistic Regression, SVM, KNN, etc. Models trained with the same inputs, loss, metrics and validation protocol as traditional baselines.|
||Criterion Data preprocessing and exploratory analysis Data split pipeline Baselines Live explanation|5. Stage 2 — Tree-based and Neural Network|Pts 0.5 0.5 3 1.0||
||Lab 8 • 10%||Expand the comparison, tune one model responsibly and select a finalist using validation evidence only.||
|• • • • •|time. name. Stage 2 marking (10 points)||Define the grid search space (HPO), budget, objective and stopping rule before showing results. Checkpoint the selected model, configuration and preprocessing state for the final stage.|Add an MLP and at least two tree-based models; keep baselines from stage 1 in the same comparison. Use the same split, windows and metrics for all models. Report parameter count and training and inference Show grid search trials table/plot and select one final model using evidence, not a preferred architecture|
||Criterion Models implementations Controlled comparison HPO evidence Model selection||Pts|4.0 2.0 1.0 1.5 5|

|||DS3000 Project 2026||Course Project|
|---|---|---|---|---|
||Criterion Live explanation Deployment is optional.|Pts 6. Stage 3 — Final full-project demonstration Lab 11 • 15% • This is the full project presentation|Present the entire project from problem definition to MLP and CNN modelling, proper HPO, any complementary analysis, and final conclusions through the executed Jupyter notebook, project report, and code repository.|1.5|
|1. 2. 3. 4. 5. 6. 7. 8. • • •|6.1 Required presentation sequence baseline in one final table. Hardware deployment (optional) 6.2 Figure and table traceability Training a full model live is not required. Stage 3 marking (15 points)|Evaluation contract: data split, leakage controls, baselines and metrics. clustering (if applicable) under one controlled protocol. HPO and selection: validation evidence, trade-offs, selected configuration and why it won. limitations, at least one failure regime, and next steps. Every figure, table and quantitative claim in the four-page report must: acceptable, except for clarification purposes, such as pipeline/framework figures.|Problem and data: data analysis, target, operational interpretation, audit and representative plots. Final test: load the locked finalist, evaluate the untouched test set once, and compare every model and Reproducibility: GitHub commit, environment, run order, saved model and a working smoke test. be generated by a clearly labelled notebook cell and remain visible in the submitted notebook output; use the same caption/identifier in the report and notebook (for example, Fig. 2 or Table 1); and be shown and explained during the final demo. A report-only figure or externally assembled result is not The TA may ask the group to rerun any lightweight cell, change a displayed example, inspect an intermediate object, or explain any result.|Model development: all models developed in previous stages plus deep learning (if data size allows), and Additional analysis: uncertainty/fairness analysis (optional), robustness/sensitivity evidence, deployment|
||Criterion|Pts||Evidence|
||All model implementations and end-to-end narrative|6.0||Complete modelling, coherent end-to-end project in the notebook.|
||Final test comparisons|3.0||Test evidence, correct metrics and interpretation.|
||HPO evidence|2.0||Validation evidence, selected configuration and why it won.|
||Advanced analysis|2.0||Fevidence, airness/uand failure ncertainty -analysis (optional), robustness/sensitivity regime insight.|
||Live Explanation & Reproducibility|2.0||All members defend code/results; repository can be checked. 6|

|• • •|6.3 Demo rules remove the evidence requirement.|DS3000 Project 2026 Course Project Use the final GitHub commit and one executed notebook. No slide deck, prerecorded narration or separate figure file is graded as the presentation. All members must attend and speak. The instructor/TA may direct questions to any member. Cache data, model weights and essential outputs before the lab. Internet or training-time problems do not 7. Final GitHub repository-Due date: Dec 9, 2026 at 11:59 PM. Repository Submission 1% • Due with the report Submit the repository URL and final commit hash. The instructor/TA must have access before the deadline.|
|---|---|---|
||7.1 Required repository contents||
|Path||Requirement|
||DS3000_Project_GroupNN.ipynb|The single authoritative executable artifact; run top-to-bottom with final outputs visible.|
||README.md requirements.txt or environment.yml data/README.md models/ or artifacts/|Problem, dataset/source, setup, data placement/download, exact run order, expected runtime and final commit. Pinned or bounded dependencies sufficient to reproduce the notebook. Only instructions or small permitted data. Do not commit large, restricted or licensed raw files. Optional small checkpoints/results if GitHub limits and dataset/model licences allow.|
|• • • • •|core work into .py scripts. caches. and you will lose Stage’s marks. experiments and secret values. markups can be found at this link: must be demonstrated in Lab 11.|All executable modelling, analysis and figure-generation code must be in the Jupyter notebook. Do not move Use relative paths; never commit credentials, access tokens, private data, absolute local paths or generated Use meaningful commits across the term. A last-minute code dump is not evidence of the staged process, Group members' commits will be tracked for individual marking. The final notebook must be restarted and run top-to-bottom before submission. Keep outputs; remove dead 8. Four-page full report (4 pages) - Due date: Dec 9, 2026 at 11:59 PM. Report Submission 10% • Due with the repository Groups should submit a final project report of a maximum of four pages total in IEEE two-column format, including an abstract, introduction and related work, dataset description, methodology details, experimental results, conclusion and limitation discussion, figures, tables, captions, references, and a description of group members’ contributions (what part of the project each group member worked on). The templates for MS Word/LaTeX Report Template. The notebook may contain additional diagnostic evidence, but the report must stand on its own within four pages and every included exhibit 7|

|9. Project grading summary||
|---|---|
|Component|Weight|
|Stage 1 in-lab demo|5%|
|Stage 2 in-lab demo|10%|
|Stage 3 final full-project demo|15%|
|Final GitHub repository|1%|
|Four-page full report|14%|
|TOTAL|45%|

## 9.1 Individual accountability

The project is completed in groups of four, but equal individual marks are not automatic. The instructor may adjust an individual’s project mark using:

- answers during any of the three demos;
- the ability to explain any major preprocessing, model, metric, figure or result;
- GitHub history and a concise contribution log in the notebook; and
- documented peer/instructor evidence of substantially unequal participation.
A member who cannot explain the group’s work may receive a lower individual mark even when the code runs.

## 9.2 Academic integrity and tool use

- Cite datasets, libraries, papers, tutorials and reused code. Follow the course policy for generative-AI tools and disclose substantial assistance.
- Published solutions may be read for context, but copying a solution notebook, result table or analysis without attribution and independent understanding is unacceptable.
- Do not fabricate runs, cherry-pick test windows, alter the test set after viewing results, or present externally created figures as notebook output.
# 10. Optional Jetson deployment bonus

Subject to device availability and instructor approval, a group may earn up to +2 project percentage points for a reproducible on-device deployment of the locked final model or a justified lightweight alternative. Show latency/resource measurements, numerical agreement or explained differences, and an edge-suitability discussion. Bonus work cannot replace any required evidence and remains subject to the course-grade cap.