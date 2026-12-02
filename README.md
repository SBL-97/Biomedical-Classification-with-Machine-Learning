# Biomedical classification and experimental design in R

This coursework contains two separate investigations. Task II evaluates a biomedical classifier on groups held out of training. Task I asks whether four configurations of a differential-evolution optimiser produce different losses.

| | Analysis | Report |
| --- | --- | --- |
| Task II · Classification | [Working R Markdown](Task02.Rmd) | [Submitted PDF](Submitted%20Files/Task02.pdf) |
| Task I · Optimisation experiment | [Working R Markdown](Task01.Rmd) | [Submitted PDF](Submitted%20Files/Task01.pdf) |

## Results and interpretation

**Classification.** Task II keeps observations with the same `Info_group` together in the train/test split and in five-fold cross-validation. The submitted comparison reports mean cross-validation F1 of 0.593 for random forest, 0.476 for logistic regression and 0.470 for penalised logistic regression. On the labelled test split, the final prediction table reports **F1 0.607, ROC AUC 0.762 and accuracy 0.664** (PDF p. 34). The separate holdout file is used to generate unlabelled predictions.

**Experimental design.** Task I analyses repeated runs on one problem and then compares methods across problems. Method D had the lowest observed mean loss in the single-problem experiment. The report checks variance assumptions before interpreting the pairwise comparisons and gives the multi-problem contrasts separately.

## File layout

- The working R Markdown files and their original RDS inputs are at the repository root. The [submission folder](Submitted%20Files/) preserves the submitted sources, reports and prediction file together. The final chunk of Task II writes `mypreds.rds` in the working directory.
- [Assessment briefs](briefs/) describe the tasks. [Rendered files](rendered/) holds earlier render outputs, including logs, figures and a copy of the Task II PDF. [old/](old/) contains an earlier Task II source.
- Open the submitted PDFs to review the results without an R environment. For the source, use the root working files in RStudio. Each file’s setup chunk specifies the required packages, including the ExpDE assessment package used by Task I.
